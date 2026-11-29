<!--

                  This file is part of the Folding@home Client.

          The fah-client runs Folding@home protein folding simulations.
                    Copyright (c) 2001-2026, foldingathome.org
                               All rights reserved.

       This program is free software; you can redistribute it and/or modify
       it under the terms of the GNU General Public License as published by
        the Free Software Foundation; either version 3 of the License, or
                       (at your option) any later version.

         This program is distributed in the hope that it will be useful,
          but WITHOUT ANY WARRANTY; without even the implied warranty of
          MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
                   GNU General Public License for more details.

     You should have received a copy of the GNU General Public License along
     with this program; if not, write to the Free Software Foundation, Inc.,
           51 Franklin Street, Fifth Floor, Boston, MA 02110-1301 USA.

                  For information regarding this software email:
                                 Joseph Coffland
                          joseph@cauldrondevelopment.com

-->

<script>
import {toRaw} from 'vue'


const control = /[\x00-\x1f\x7f]/
const pem     = /-----BEGIN CERTIFICATE-----[^]+?-----END CERTIFICATE-----/

const states = {
  disabled:        'Disabled',
  unconfigured:    'Enabled but not configured',
  connecting:      'Connecting',
  ok:              'Connected',
  retrying:        'Server unavailable, retrying',
  config_error:    'Settings or permissions are wrong',
  schema_mismatch: 'Tables are not compatible'
}

const step_names = {
  server: 'Server', database: 'Database', tables: 'Tables', insert: 'Insert'
}

const seal_name   = 'fah-clickhouse-password-1'
const seal_codes  = ['seal_required', 'seal_invalid']
const seal_error  =
  'The password could not be delivered to the machine, enter it again'
const seal_failed =
  'The password could not be encrypted for that machine, nothing was sent'

// The connection a Save was started with, by its request
const operations = new WeakMap()

// Seconds between reads of the settings while the tab is shown
const refresh_wait = 15

// Seconds to find the machines to import from, and to read one
const import_wait = 10

// Seconds after which they are asked again when the control is used
const import_fresh = 30

// Milliseconds the machines must stay unchanged before they are asked
const import_settle = 300


// The client takes a URL without a scheme as https
function normalize_url(url) {
  url = (url || '').trim()
  if (url && !/^[a-z][a-z\d+.-]*:\/\//i.test(url)) url = 'https://' + url
  return url
}


function utf8(s) {return new TextEncoder().encode(s)}


// The client counts limits in UTF-8 bytes
function bytes(s) {return utf8(s).length}


// Resolves with nothing once the time is up
function within(promise, ms) {
  let timer
  let timeout =
    new Promise(resolve => timer = setTimeout(resolve, Math.max(0, ms)))
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer))
}


// A status of a machine whose settings can be read from here
function readable(reply) {
  return !!reply && !reply.error && !reply.code &&
    typeof reply.state == 'string' && !!reply.state
}


// What an import takes from another machine's saved settings
function import_values(reply) {
  let config = reply && !reply.error && !reply.code && reply.config
  if (!config || typeof config != 'object') return

  let {enabled, url, database, user, ca, queue_max} = config
  if (typeof enabled != 'boolean' || !Number.isInteger(queue_max) ||
      ![url, database, user, ca].every(s => typeof s == 'string')) return
  return {enabled, url, database, user, ca, queue_max}
}


export default {
  props: ['mach', 'saving', 'shown'],


  data() {
    return {
      form:           undefined,
      saved:          undefined,
      password_set:   false,
      status:         undefined,
      password:       '',
      clear_password: false,
      show_ca:        false,
      denied:         false,
      no_reply:       false,
      load_error:     '',
      testing:        false,
      polling:        false,
      left:           false,
      stale:          false,
      error:          '',
      read_error:     '',
      storage_failed: false,
      test:           undefined,
      edits:          0,
      type:           'clickhouse',

      // Importing the settings of another machine into the form
      import_sources:   [],
      import_searching: false,
      import_found:     0,
      import_late:      false,
      import_reading:   '',
      import_error:     '',
      import_hint:      false,
      import_id:        ''
    }
  },


  watch: {
    shown() {this.show()},

    // A refusal holds only for the session that gave it
    session(session) {
      if (!session) return
      if (!this.denied) return this.reconnected()
      this.denied = false
      this.missed = true
      this.show()
    },

    // A new relayed login is checked at once, its state may never come
    conn() {
      this.cancel_import()
      if (this.key_unusable()) this.discard()
    },

    // Once the watchers above have cancelled what they cancel.  A Save
    // neither drops the entries nor asks again.  A burst of changes is asked
    // about once.
    import_targets: {
      flush: 'post',
      handler(targets) {
        if (this.saving) return
        let last = this.import_last
        this.import_last = targets
        if (!targets) return this.cancel_import()

        let same = !!last && last.length == targets.length &&
          targets.every((conn, i) => conn === last[i])
        if (same && (this.import_searching || this.import_found)) return
        if (!last) return this.find_sources()

        this.stop_search()
        this.import_searching = true
        this.import_timer = setTimeout(this.find_sources, import_settle)
      }
    },

    password(p) {if (p) this.import_hint = false}
  },


  computed: {
    connected() {return this.mach.is_connected()},


    // Also changes when a new relayed login replaced the connection
    session() {return this.connected && this.mach.get_session()},


    // A new relayed login replaces it before the session changes
    conn() {return toRaw(this.mach.get_conn())},


    relayed()   {return !this.mach.is_direct()},
    here()      {return this.relayed ? 'that' : 'this'},
    url()       {return normalize_url(this.form.url)},
    ca()        {return this.form.ca.trim() ? this.form.ca : ''},


    // A sealed password shares one RSA-OAEP block with 98 bytes of padding
    // and context.  None without the machine's key, nothing can be sent then.
    password_max() {
      if (!this.relayed) return 1024
      let key = (this.get_login() || {}).key
      if (!key) return
      let size = Math.ceil(key.algorithm.modulusLength / 8)
      return Math.min(1024, size - 98)
    },


    errors() {
      let f = this.form, e = {}

      if (2048 < bytes(this.url))
        e.url = 'The URL can be at most 2048 bytes long'

      else if (this.url) {
        let u
        try {u = new URL(this.url)} catch (err) {}

        if (!u) e.url = 'The URL is not valid'
        else if (!/^https?:$/.test(u.protocol))
          e.url = 'The URL must start with http:// or https:// (the ' +
            'ClickHouse HTTP interface)'
        else if (u.username || u.password)
          e.url = 'Enter the user and password in their own fields'
        else if (/[?#]/.test(this.url))
          e.url = 'The URL cannot have a query or fragment'

      } else if (f.enabled) e.url = 'Enter the URL'

      if (64 < f.database.length)
        e.database = 'The database name can be at most 64 characters long'
      else if (f.database && !/^[A-Za-z_]\w*$/.test(f.database))
        e.database = 'The database name may only contain letters, digits ' +
          'and _ and must not start with a digit'
      else if (!f.database && f.enabled) e.database = 'Enter the database'

      if (256 < bytes(f.user))
        e.user = 'The user can be at most 256 bytes long'
      else if (control.test(f.user))
        e.user = 'The user cannot contain control characters'
      else if (f.enabled && !f.user.trim()) e.user = 'Enter the user'

      let limit = this.password_max
      if (limit && limit < bytes(this.password))
        e.password = this.relayed ?
          `Sent from here the password can be at most ${limit} bytes long` :
          'The password can be at most 1024 bytes long'
      else if (control.test(this.password))
        e.password = 'The password cannot contain control characters'

      if (65536 < bytes(this.ca))
        e.ca = 'The CA certificate can be at most 65536 bytes long'
      else if (this.ca && !pem.test(this.ca))
        e.ca = 'Paste one or more PEM certificates'

      let max = f.queue_max
      if (!Number.isInteger(max) || max < 1000 || 10000000 < max)
        e.queue_max = 'The queue limit must be from 1000 to 10000000 rows'

      return e
    },


    // Nothing to save is never invalid
    valid() {
      return !this.form || this.denied || this.$util.isEmpty(this.errors)
    },


    candidate() {
      let {enabled, database, user, queue_max} = this.form
      return {enabled, url: this.url, database, user, ca: this.ca, queue_max}
    },


    changed() {
      if (!this.form || this.denied) return false
      return !!this.password || this.clear_password ||
        !this.$util.isEqual(this.candidate, this.saved)
    },


    // The client keeps the stored password only for the saved URL, user and
    // CA certificate.  Any difference warns.
    password_dropped() {
      let saved = this.saved
      return this.password_set && !this.password && !this.clear_password &&
        (this.url != saved.url || this.form.user != saved.user ||
         this.ca != saved.ca)
    },


    // Also a test started from another browser
    test_running() {
      return this.testing || !!(this.status || {}).testing
    },


    busy()   {return this.saving || this.testing},
    locked() {return this.saving || !this.connected},


    // Not while the saved settings of this machine cannot be read
    import_usable() {
      return !this.locked && !this.read_error && !this.storage_failed &&
        !this.denied
    },


    // The connections the entries were asked over.  None while the control
    // is not shown or cannot be used.
    import_targets() {
      if (!this.shown || !this.form || !this.import_usable) return
      return [this.conn,
        ...this.import_candidates().map(mach => toRaw(mach.get_conn()))]
    },


    import_prompt() {
      return this.import_reading ?
        `Importing settings from ${this.import_reading}...` : 'Select a machine'
    },


    // A listed machine that can be imported from
    import_source() {
      let id = this.import_id
      return this.import_list.find(s => s.id == id && s.configured)
    },


    can_import() {
      return this.import_usable && !!this.import_found &&
        !this.import_searching && !!this.import_source
    },


    // Machines of the same name are told apart by their id
    import_list() {
      let names = Object.create(null)
      for (let s of this.import_sources)
        names[s.name] = (names[s.name] || 0) + 1

      return this.import_sources.map(s => Object.assign({}, s, {
        text: 1 < names[s.name] ? `${s.name} (${s.id.slice(0, 8)})` : s.name
      })).sort((a, b) => a.text.localeCompare(b.text))
    },


    can_test() {
      return this.valid && !!this.url && !!this.form.database && !this.busy &&
        !this.test_running && this.connected
    },


    password_placeholder() {
      if (this.clear_password)   return 'Cleared on Save'
      if (this.password_dropped) return 'Enter it again for these settings'
      if (this.password_set)     return 'Stored, leave empty to keep it'
      return 'None stored'
    },


    clear_title() {
      return (this.clear_password ? 'Keep' : 'Clear') + ' the stored password'
    },


    ca_summary() {
      let count = (this.ca.match(new RegExp(pem, 'g')) || []).length
      if (!this.ca) return 'None'
      return count == 1 ? '1 certificate' : `${count} certificates`
    },


    messages() {
      let l = []
      if (!this.connected) l.push('Not connected to the client')
      l = l.concat(Object.values(this.errors))
      if (this.password_dropped)
        l.push('The stored password is only used with the saved URL, user ' +
          'and CA certificate.  Enter the password again.')
      if (this.stale && this.changed)
        l.push('The saved settings may have changed while the client was ' +
          'disconnected.')
      if (this.read_error) l.push(this.read_error)
      if (this.error) l.push(this.error)
      return l
    },


    state() {
      let s = this.status || {}
      return states[s.state] || s.state || ''
    },


    test_steps() {
      return ((this.test || {}).steps || []).map(step => ({
        name:    step_names[step.name] || step.name,
        result:  step.ok === null ? 'Not run' : step.ok ? 'OK' : 'Failed',
        klass:   step.ok === null ? 'not-run' : step.ok ? 'ok' : 'failed',
        message: step.message
      }))
    }
  },


  mounted() {
    this.tests    = 0
    this.searches = 0
    this.imports  = 0
    this.missed   = true
    this.show()
  },


  beforeUnmount() {
    this.left = true
    clearInterval(this.timer)
    this.cancel_import()
    this.password = ''
  },


  methods: {
    format_time(t) {return t ? this.$util.format_time(t) + ' UTC' : 'Never'},


    // Nothing is read while the tab is hidden.  Shown, it reads at once: as a
    // reconnection does when it has no form or missed one, else a refresh.
    show() {
      // Leaving the tab drops the import entries, also during a Save
      if (!this.shown) this.cancel_import()
      clearInterval(this.timer)
      if (!this.shown || this.denied) return
      this.timer = setInterval(this.refresh, refresh_wait * 1000)

      if (this.missed || !this.form) this.reconnected()
      else this.refresh()
    },


    // Not sent if the tab moved on while it waited for an earlier request,
    // after the client refused them or to a key that cannot be used.  Only a
    // Save is still sent once the tab was left, a read only while it is shown.
    async request(op, cmd, data, timeout) {
      let current = () =>
        !this.denied && (op.save || !this.left) && (data || this.shown) &&
        this.is_current(op) && !this.key_unusable()
      let reply =
        await this.mach.request_clickhouse(cmd, data, timeout, current)

      if (reply && reply.code == 'local_only') {
        this.denied = true
        clearInterval(this.timer)
      }

      return reply
    },


    // What a verified relayed login established, see NodeMachConn
    get_login() {
      let conn = toRaw(this.mach.get_conn())
      return conn ? conn.get_login() : undefined
    },


    // A relayed machine whose key cannot be used to seal a password gets no
    // requests from here
    key_unusable() {
      return this.relayed && !!this.mach.get_conn() &&
        !(this.get_login() || {}).key
    },


    // A request belongs to the connection it was started with.  Its reply,
    // or its sealing, is dropped once that changed.
    operation() {return {conn: toRaw(this.mach.get_conn())}},


    is_current(op) {return op.conn === toRaw(this.mach.get_conn())},


    // Once the key cannot be used, what the machine sent and what was typed
    // for it go
    discard() {
      this.cancel_import()
      this.testing        = false
      this.form           = undefined
      this.saved          = undefined
      this.status         = undefined
      this.test           = undefined
      this.password       = ''
      this.clear_password = false
      this.password_set   = false
      this.show_ca        = false
      this.no_reply       = false
      this.stale          = false
      this.error          = ''
      this.read_error     = ''
      this.storage_failed = false
      this.load_error     = ''
      this.import_hint    = false
    },


    set_status(status) {
      this.status = status

      // A busy reply is out of date once no test runs
      if ((this.test || {}).code == 'busy' && !status.testing)
        this.test = undefined
    },


    set_settings(reply, keep_form) {
      this.saved          = reply.config
      this.password_set   = reply.password_set
      this.storage_failed = false
      this.set_status(reply.status)
      if (!keep_form) this.form = Object.assign({}, reply.config)
    },


    // One at a time on a connection.  The values of a reply that could not
    // read the saved settings are not the saved settings.
    async load() {
      let loading = this.loading && this.is_current(this.loading)
      if (loading || this.key_unusable()) return
      this.no_reply   = false
      this.load_error = ''

      let op    = this.loading = this.operation()
      let reply = await this.request(op, 'clickhouse')
        .finally(() => {if (this.loading === op) this.loading = undefined})
      if (this.left || this.denied || !this.is_current(op)) return
      if (!reply && !this.shown) return this.missed = true
      if (!reply) return this.no_reply = true
      if (!reply.config || reply.code == 'storage')
        return this.load_error = reply.error || 'No reply from the client'

      this.set_settings(reply)
      this.show_ca = false
    },


    // Keeps unsaved edits.  A hidden tab reads once it is shown, also when
    // the tab was hidden before the read could be sent.  A read that got no
    // reply, or got it during a Save or Test, is made again at the next
    // refresh or return to the tab.
    async reconnected() {
      if (this.left || this.denied || this.key_unusable()) return
      if (!this.shown) return this.missed = true
      this.missed = false
      if (!this.form) return this.load()

      let op    = this.operation()
      let reply = await this.request(op, 'clickhouse')
      if (this.left || this.denied) return
      if (!reply || this.busy) return this.missed = true
      let failed = this.storage_failed && this.read_error
      if (!this.is_current(op) || !this.read_reply(reply)) return

      this.set_settings(reply, this.changed)

      // Edits that now match the saved values were saved after all
      if (this.changed) this.stale = true
      else this.error = ''

      // The reason a Save could not store the edits stays with them, as it
      // does without a reconnection
      if (this.changed && failed) {
        this.read_error     = failed
        this.storage_failed = true
      }
    },


    // A read answered with an error keeps the form and shows the error
    read_reply(reply) {
      let ok = !!reply.config && reply.code != 'storage'
      this.read_error =
        ok ? '' : reply.error || 'The saved settings could not be read'
      this.storage_failed = false
      return ok
    },


    // The settings too while the form is unchanged, they may be changed from
    // another browser
    async refresh() {
      if (!this.shown || !this.form || this.busy || this.polling ||
          !this.connected) return
      if (this.missed) return this.reconnected()

      let read = !this.changed
      let cmd  = read ? 'clickhouse' : 'clickhouse_status'
      let op   = this.operation()
      this.polling = true
      let reply = await this.request(op, cmd)
      this.polling = false

      if (this.left || this.denied || !reply || this.busy) return
      if (!this.is_current(op)) return

      // Only a read that succeeded clears a read error, and only a read sets
      // one
      if (reply.state) this.set_status(reply)
      else if (read && this.read_reply(reply))
        this.set_settings(reply, this.changed)
    },


    // A test result belongs to the values it was run with
    edited() {
      this.edits++
      this.test = undefined
    },


    toggle_clear() {
      this.clear_password = !this.clear_password
      this.password = ''
      if (this.clear_password) this.import_hint = false
      this.edited()
    },


    candidate_data() {
      let data = {config: this.candidate}
      if (this.password) data.password = this.password
      else if (this.clear_password) data.password = ''
      operations.set(data, Object.assign(this.operation(), {save: true}))
      return data
    },


    // One RSA-OAEP block to the machine's key: a hash of what the password
    // is for, then the password
    async seal(conn, config, password) {
      let {id, account, key} = conn.get_login()
      let fields = [seal_name, id, account, config.url, config.user, config.ca]
      let framed = fields.map(s => {
        let b = utf8(s)
        return [...utf8(b.length + ':'), ...b]
      })

      let context = await this.$crypto.sha256(
        this.$util.buf2str(Uint8Array.from(framed.flat())))
      let pass  = utf8(password)
      let plain = new Uint8Array(context.length + pass.length)
      plain.set(this.$util.str2buf(context))
      plain.set(pass, context.length)

      try {
        let block = await this.$crypto.rsa_encrypt(key, plain)
        return this.$util.urlbase64_encode(block)

      } finally {
        pass.fill(0)
        plain.fill(0)
      }
    },


    // The request as sent.  On a relayed connection a password goes sealed,
    // never in clear.  Undefined if the tab moved on meanwhile (a Save goes
    // on, as in request()), throws if the password could not be sealed.
    async sealed(op, data) {
      if (!this.relayed) return data

      let {password, ...msg} = data
      if (password != undefined)
        msg.sealed = await this.seal(op.conn, msg.config, password)

      if ((op.save || !this.left) && this.is_current(op)) return msg
    },


    // The text of an error.  A sealed password the client could not use has
    // to be typed again.
    reply_error(reply) {
      if (!seal_codes.includes(reply.code)) return reply.error
      this.password       = ''
      this.clear_password = false
      return seal_error
    },


    // Called by the page's Save, which locks the form meanwhile, with the
    // request taken when Save was pressed.  Resolves with whether the client
    // stored the settings.
    async save(data) {
      let op = operations.get(data) ||
        Object.assign(this.operation(), {save: true})
      let msg

      // Only this Save's errors are shown
      this.error = ''
      if (this.storage_failed) this.read_error = ''

      try {
        msg = await this.sealed(op, data)
      } catch (e) {
        if (!this.left && this.is_current(op)) this.error = seal_failed
        return false
      }

      if (!msg) return false

      let reply = await this.request(op, 'clickhouse', msg)

      if (this.left) return !!reply && !!reply.config && !reply.error
      if (!this.is_current(op)) return false

      if (!reply || !reply.config) {
        this.error =
          (reply && this.reply_error(reply)) || 'No reply from the client'
        return false
      }

      if (reply.error) {
        // As after a read that failed, until one succeeds
        if (reply.code == 'storage') {
          this.set_status(reply.status)
          this.read_error     = reply.error
          this.storage_failed = true

        } else {
          this.set_settings(reply, true)
          this.error = this.reply_error(reply)
        }

        return false
      }

      this.set_settings(reply)
      this.password       = ''
      this.clear_password = false
      this.stale          = false
      this.read_error     = ''
      this.import_hint    = false
      return true
    },


    async run_test() {
      if (!this.can_test) return

      let op       = this.operation()
      let edits    = this.edits
      let test     = ++this.tests
      let failed   = false
      let reply
      this.testing = true
      this.test    = undefined

      try {
        let msg = await this.sealed(op, this.candidate_data())
        if (msg) reply = await this.request(op, 'clickhouse_test', msg, 120)
      } catch (e) {failed = true}

      // A test given up with its connection leaves a later one running
      if (test == this.tests) this.testing = false

      if (this.left || this.denied || !this.is_current(op)) return

      // Only for the values tested, a password typed since stays
      if (edits == this.edits) {
        let error = failed ? seal_failed :
          reply && reply.error && this.reply_error(reply)

        this.test = error ? Object.assign({ok: false}, reply, {error}) :
          reply || {ok: false, error: 'No reply from the client'}
      }

      this.refresh()
    },


    // A relayed machine only with a key that can be used and while it is a
    // machine of the account
    import_allowed(mach) {
      if (!mach.get_info().clickhouse) return false
      if (mach.is_direct()) return true

      let conn  = toRaw(mach.get_conn())
      let id    = mach.get_id()
      let machs = this.$account.data.machines || []
      return !!conn && !!(conn.get_login() || {}).key &&
        machs.some(m => m.id == id)
    },


    // Hidden machines too: one reachable both ways comes once per connection
    import_candidates() {
      let id = this.mach.get_id()
      return Object.values(this.$machs.machines).filter(mach =>
        mach.is_connected() && mach.get_id() && mach.get_id() != id &&
        this.import_allowed(mach))
    },


    // The machine of a listed source, if it can still be read from here
    import_machine(source) {
      let machs = this.$machs
      let mach  = source.direct ? machs.get_direct() : machs.get(source.id)
      if (mach && mach.get_id() == source.id &&
          this.import_candidates().includes(mach)) return mach
    },


    // Replies are dropped once the form they were for is gone
    import_current(op) {
      return !this.left && !this.denied && !!this.form && this.shown &&
        this.is_current(op)
    },


    // An import still being read is not wanted any more
    stop_import() {
      this.imports++
      this.import_reading = ''
      this.import_error   = ''
    },


    // A search still running is not wanted any more, its entries stay
    stop_search() {
      this.searches++
      clearTimeout(this.import_timer)
    },


    cancel_import() {
      this.stop_search()
      this.stop_import()
      this.import_id        = ''
      this.import_sources   = []
      this.import_searching = false
      this.import_found     = 0
    },


    refresh_sources() {
      if (this.import_targets && !this.import_searching &&
          import_fresh * 1000 < Date.now() - this.import_found)
        this.find_sources()
    },


    // Asks every candidate when the control is shown, when the machines
    // change and on use once the answers are old.  A machine that answers
    // from both connections is listed by the direct one.  One whose
    // connection closed or was replaced meanwhile was not late.  The earlier
    // entries and the selection stay until all have answered.
    async find_sources() {
      let search   = ++this.searches
      let op       = this.operation()
      let deadline = Date.now() + import_wait * 1000
      let current  = () => search == this.searches && Date.now() < deadline &&
        this.import_current(op)
      let late     = new Set()
      let sources  = []

      this.import_searching = true

      let ask = async mach => {
        let id     = mach.get_id()
        let conn   = toRaw(mach.get_conn())
        let direct = mach.is_direct()
        let reply  = await within(mach.request_clickhouse(
          'clickhouse_status', {}, import_wait, current), deadline - Date.now())

        if (search != this.searches) return
        if (!this.import_current(op)) return this.cancel_import()

        if (!reply) {
          if (mach.is_connected() && toRaw(mach.get_conn()) === conn)
            late.add(id)
          return
        }

        // Also listed with nothing to import, but cannot be chosen then
        if (!readable(reply)) return
        let name       = mach.get_name()
        let unreadable = !!reply.unreadable
        let configured = !!reply.configured && !unreadable
        let source     = sources.find(s => s.id == id)
        let entry      = {name, direct, configured, unreadable}
        if (!source) sources.push(Object.assign({id}, entry))
        else if (direct) Object.assign(source, entry)
      }

      await Promise.all(this.import_candidates().map(ask))
      if (search != this.searches) return
      if (!this.import_current(op)) return this.cancel_import()
      this.import_sources   = sources
      this.import_searching = false
      this.import_found     = Date.now()
      this.import_late      =
        [...late].some(id => !sources.some(s => s.id == id))

      // The selection is kept while its machine is listed and configured
      let id = this.import_id
      if (!sources.some(s => s.id == id && s.configured)) this.import_id = ''
    },


    // Why a listed machine cannot be imported from
    import_note(source) {
      if (source.unreadable) return ' (settings cannot be read)'
      return source.configured ? '' : ' (not configured)'
    },


    import_failed(name, reply) {
      if (!reply) return `No reply from ${name}`
      if (reply.code == 'local_only')
        return `${name} only shows its settings to a browser on the machine ` +
          'itself or to a page signed in to its account'
      return `The settings of ${name} could not be read` +
        (reply.error ? ': ' + reply.error : '')
    },


    // The control shows its first entry again
    import_selected() {
      let source = this.can_import && this.import_source
      this.import_id = ''
      if (source) this.import_from(source)
    },


    // Six fields of the form, never the password.  Nothing is saved, the
    // page's Save and Cancel apply as after typing.  A later choice wins.
    async import_from(source) {
      let run      = ++this.imports
      let op       = this.operation()
      let mach     = this.import_machine(source)
      let name     = source.text
      let deadline = Date.now() + import_wait * 1000
      let current  = () => run == this.imports && Date.now() < deadline &&
        this.import_current(op)

      this.import_reading = ''
      this.import_error   = ''
      if (!mach)
        return this.import_error = `${name} can no longer be read from here`

      this.import_reading = name
      let reply = await within(mach.request_clickhouse(
        'clickhouse', {}, import_wait, current), deadline - Date.now())

      if (run != this.imports) return
      if (!this.import_current(op)) return this.cancel_import()
      this.import_reading = ''

      let values = import_values(reply)
      if (!values)
        return this.import_error =
          this.import_failed(name, reply) + ', nothing was imported'

      // Its URL or database may have been removed since it was asked
      if ((reply.status || {}).configured === false) {
        let listed = this.import_sources.find(s => s.id == source.id)
        if (listed) listed.configured = false
        return this.import_error =
          `${name} is not configured, nothing was imported`
      }

      Object.assign(this.form, values)
      this.password       = ''
      this.clear_password = false
      this.import_hint    = !!reply.password_set
      this.edited()
    }
  }
}
</script>

<template lang="pug">
fieldset.settings.view-panel.clickhouse-settings
  legend
    HelpBalloon(name="External Telemetry TSDB")
      p.
        Send the GPU telemetry and Work Unit start, finish and credit events
        of {{here}} machine to an external time series database, for example
        to build your own dashboards.  ClickHouse over its HTTP interface is
        the only type for now.
      p.
        These settings belong to {{here}} machine only.  They can be changed
        from a browser on the machine itself and from pages signed in to the
        account the machine is linked to.
      p.
        Test tries the values in the form without saving them.  It creates
        the tables if they do not exist.  The row counts below, except Rows
        Queued, are since the client started.

  p.clickhouse-note(v-if="denied").
    External Telemetry TSDB settings can only be changed from a browser on
    the machine itself or from a page signed in to the account the machine
    is linked to.

  p.clickhouse-note(v-else-if="key_unusable()").
    The settings of that machine cannot be changed from here.

  .clickhouse-note(v-else-if="!form && (no_reply || load_error)")
    span {{load_error || 'No reply from the client'}}
    Button(text="Retry", icon="refresh", @click="load")

  p.clickhouse-note(v-else-if="!form") Loading...

  template(v-else)
    .setting
      HelpBalloon(name="Import Settings"): p.
        Imports the settings of the selected machine into the form, all
        except the password.  Nothing is saved until Save, and Cancel undoes
        it.

      .clickhouse-import
        select(v-model="import_id", :disabled="!import_usable",
          @focus="refresh_sources",
          title="The machine to import the settings from")
          option(value="") {{import_prompt}}
          option(v-if="!import_found", disabled) Looking for machines...

          template(v-else)
            option(v-for="source in import_list", :key="source.id",
              :value="source.id", :disabled="!source.configured")
              | {{source.text}}{{import_note(source)}}

            option(v-if="!import_list.length", disabled).
              No other machine's settings can be read from here
            option(v-if="import_late", disabled).
              Some machines did not answer in time

        Button(text="Import", icon="download", :disabled="!can_import",
          @click="import_selected",
          title="Import the settings except the password")

    .setting(v-if="import_error")
      label
      .clickhouse-import-error {{import_error}}

    .setting
      HelpBalloon(name="Type"): p.
        The kind of database to send to.  ClickHouse over its HTTP interface,
        usually port 8123 for HTTP or 8443 for HTTPS, is the only one
        supported for now.  The native protocol of #[tt clickhouse-client],
        usually ports 9000 and 9440, is not supported.

      select(v-model="type", :disabled="locked", title="Database type")
        option(value="clickhouse") ClickHouse (HTTP)

    template(v-if="type == 'clickhouse'")
      .setting
        HelpBalloon(name="Enabled"): p.
          Send data to the server.  While the server cannot be reached the data
          is queued on {{here}} machine and sent later.

        input(v-model="form.enabled", type="checkbox", :disabled="locked",
          title="Send GPU telemetry to ClickHouse")

      .setting
        HelpBalloon(name="URL"): p.
          The address of the ClickHouse HTTP interface, usually port 8123 for
          HTTP or 8443 for HTTPS, for example #[tt https://host:8443].  The
          native protocol of #[tt clickhouse-client], usually ports 9000 and
          9440, is not supported.  A URL without #[tt http://] or
          #[tt https://] is taken as HTTPS.  With #[tt http://] the password
          and the data are sent unencrypted.

        input(v-model="form.url", placeholder="https://host:8443",
          :class="{error: errors.url}", :disabled="locked", spellcheck="false",
          @input="edited", title="ClickHouse server URL")

      .setting
        HelpBalloon(name="Database"): p.
          The database to write to.  It must already exist.  Letters, digits
          and _ only.

        input(v-model="form.database", :class="{error: errors.database}",
          :disabled="locked", spellcheck="false", @input="edited",
          title="ClickHouse database")

      .setting
        HelpBalloon(name="User"): p.
          The ClickHouse user.  It needs permission to create and insert into
          the tables in the database.

        input(v-model="form.user", :class="{error: errors.user}",
          :disabled="locked", spellcheck="false", autocomplete="off",
          @input="edited", title="ClickHouse user")

      .setting
        HelpBalloon(name="Password"): p.
          Stored on {{here}} machine in the client's database, not encrypted,
          and never shown again.  Leave empty to keep it.  It is only used with
          the URL, user and CA certificate it was saved with: if you change any
          of them, enter the password again.

        input(v-model="password", type="password", autocomplete="new-password",
          :placeholder="password_placeholder",
          :disabled="clear_password || locked",
          :class="{error: errors.password || password_dropped}",
          @input="edited", title="ClickHouse password")

        .setting-actions(v-if="password_set")
          Button.button-icon(:icon="clear_password ? 'undo' : 'trash'",
            @click="toggle_clear", :disabled="locked",
            :title="clear_title")

      .setting(v-if="import_hint")
        label
        .clickhouse-import-hint.
          The source machine has a password stored.  It cannot be imported,
          enter it here.

      .setting
        HelpBalloon(name="CA Certificate"): p.
          For a server with a self-signed certificate, paste the PEM text of the
          certificate authority to trust.  Not needed for HTTP or for servers
          with a certificate from a public authority.

        .clickhouse-ca
          .clickhouse-ca-summary
            span {{ca_summary}}
            Button(:text="show_ca ? 'Hide' : 'Edit'",
              :icon="show_ca ? 'chevron-up' : 'pencil'",
              @click="show_ca = !show_ca",
              title="Show the CA certificate")

          textarea(v-if="show_ca", v-model="form.ca", rows="8",
            spellcheck="false", :class="{error: errors.ca}", :disabled="locked",
            @input="edited", placeholder="-----BEGIN CERTIFICATE-----",
            title="CA certificate in PEM format")

      .setting
        HelpBalloon(name="Queue Limit"): p.
          The most rows kept on {{here}} machine while the server cannot be
          reached, from 1000 to 10000000.  Each row is about 400 bytes; the
          oldest rows are dropped first.  One GPU sampled every second gives
          86400 rows a day.

        input(v-model.number="form.queue_max", type="number", min="1000",
          max="10000000", step="1", :class="{error: errors.queue_max}",
          :disabled="locked",
          title="Rows kept while the server cannot be reached")

      .clickhouse-actions
        .clickhouse-messages
          div(v-for="message in messages") {{message}}

        Button(text="Test", icon="plug", :disabled="!can_test",
          @click="run_test",
          title="Test these settings without saving them")

      .clickhouse-test(v-if="test_running || test")
        p.clickhouse-note(v-if="testing").
          Testing, this can take a minute or more...
        p.clickhouse-test-error(v-else-if="test && test.error") {{test.error}}
        p.clickhouse-note.clickhouse-test-other(v-else-if="test_running").
          A connection test is running

        table.view-table(v-if="test_steps.length")
          thead
            tr
              th Test
              th Result
              th Message

          tbody
            tr(v-for="step in test_steps",
              :class="'clickhouse-step-' + step.klass")
              td {{step.name}}
              td.clickhouse-step-result {{step.result}}
              td.clickhouse-step-message {{step.message}}

      .clickhouse-status(v-if="status")
        .info-group
          info-item(label="State", :content="state")
          info-item(label="Server", :content="status.server_version || '-'")

        .info-group
          info-item(label="Last Insert",
            :content="format_time(status.last_success)",
            title="Last successful insert since the client started")
          info-item(label="Next Retry", v-if="status.next_retry",
            :content="format_time(status.next_retry)")

        .info-group
          info-item(label="Rows Sent", :content="status.rows_sent",
            title="Rows sent since the client started")
          info-item(label="Rows Queued", :content="status.rows_queued")
          info-item(label="Rows Dropped", :content="status.rows_dropped",
            title="Rows dropped since the client started")

        .info-group(v-if="status.rows_truncated")
          info-item(label="Rows Truncated", :content="status.rows_truncated",
            title="Rows truncated since the client started")

        .clickhouse-last-error(v-if="status.last_error")
          label(title="Last error since the client started").
            Last error at {{format_time(status.last_error_time)}}
          div {{status.last_error}}
</template>

<style lang="stylus">
.settings-view fieldset.clickhouse-settings
  .setting > label
    white-space normal

  .clickhouse-note
    margin 0
    display flex
    align-items center
    gap var(--gap)

  .clickhouse-import
    display flex
    align-items center
    gap var(--gap)

    select
      flex 1
      width 0
      min-width 0

  .clickhouse-import-error
    color var(--error-color)

  .clickhouse-import-hint
    color var(--subtitle-color)

  .clickhouse-ca
    display flex
    flex-direction column
    gap var(--gap)

    .clickhouse-ca-summary
      display flex
      align-items center
      gap var(--gap)

    textarea
      font-family var(--mono-font)
      width 100%

  .clickhouse-actions
    width 100%
    display flex
    align-items center
    gap var(--gap)

    .clickhouse-messages
      flex 1
      color var(--error-color)

  .clickhouse-test, .clickhouse-status
    width 100%
    display flex
    flex-direction column
    gap var(--gap)

  .clickhouse-test
    p
      margin 0

    .clickhouse-step-message
      white-space normal
      word-break break-word

    .clickhouse-step-ok .clickhouse-step-result
      color var(--success-color)

    .clickhouse-step-failed .clickhouse-step-result
      color var(--error-color)

  .clickhouse-status .info-item span
    white-space normal
    overflow-wrap anywhere

  .clickhouse-last-error
    label
      color var(--subtitle-color)

    div
      font-family var(--mono-font)
      white-space normal
      word-break break-word
</style>
