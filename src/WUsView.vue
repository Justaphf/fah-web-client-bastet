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
import Unit from './unit.js'


function cmp_wus(a, b) {
  return new Date(b.assign.time).getTime() - new Date(a.assign.time).getTime()
}


function unique_values(l, key) {
  l = l.reduce((set, o) => {set[o[key]] = 1; return set}, {})
  return Object.keys(l).sort()
}


function to_days(ts) {return new Date(ts).getTime() / (24 * 60 * 60 * 1000)}


function array_reduce_num(a, key, f) {
  return a.reduce((min, o) => {
      let v = o[key]
      if (isFinite(v) && (min == undefined || f(v, min))) return v
      return min
    }, undefined)
}


function array_min(a, key) {return array_reduce_num(a, key, (a, b) => a < b)}
function array_max(a, key) {return array_reduce_num(a, key, (a, b) => b < a)}


function array_avg(a, key) {
  let sum = a.reduce((sum, o) => {
    let v = o[key]
    return isFinite(v) ? sum + v : sum
  }, 0)

  let count = a.reduce((count, o) => count + (isFinite(o[key]) ? 1 : 0), 0)

  return sum / count
}


function filter_unit(filter, unit, key1, key2) {
  return filter[key1] == 'Any' || filter[key1] == unit[key2 || key1]
}


function format_tpf(tpf) {return tpf ? this.$util.time_interval(tpf) : '???'}
function format_ppd(ppd) {return isFinite(ppd) ? ppd.toLocaleString() : '???'}


function still_estimated(count, total) {
  let verb = count == 1 ? 'is' : 'are'
  return `${count} of ${total} work units ${verb} still estimated.`
}


// Remembered in this browser only
function stats_collapsed() {
  try {
    return localStorage.getItem('fah-wus-stats-collapsed') == 'true'
  } catch (e) {return false}
}


export default {
  name: 'WUsView',

  data() {
    return {
      stats_offset: 0,
      stats_collapsed: stats_collapsed(),
      filter: {
        machine:   'Any',
        project:   'Any',
        core:      'Any',
        os:        'Any',
        state:     'Any',
        resources: 'Any',
        complete:  false,
        days:      '',
      }
    }
  },


  computed: {
    columns() {
      return ['Machine', 'Project', 'Core', 'OS', 'Status', 'Progress',
        'TPF', 'PPD', 'Assign Time']
    },


    Unit() {return Unit},
    all_wus() {return Array.from(this.$machs.get_units()).sort(cmp_wus)},


    filtered() {
      return this.all_wus.length &&
        !this.$util.isEqual(this.filter, this.default_filter)
    },


    wus() {
      let days = parseFloat(this.filter.days)

      return this.all_wus.filter(unit =>
        filter_unit(this.filter, unit, 'machine'             ) &&
        filter_unit(this.filter, unit, 'project'             ) &&
        filter_unit(this.filter, unit, 'core'                ) &&
        filter_unit(this.filter, unit, 'os',       'os_title') &&
        filter_unit(this.filter, unit, 'state'               ) &&
        filter_unit(this.filter, unit, 'resources'           ) &&
        (!this.filter.days || !isFinite(this.filter.days) || (() => {
        let time = unit.unit.end_time || unit.assign.time
        return to_days(new Date()) - to_days(time) <= days
        })()) &&

        (!this.filter.complete || unit.wu_progress == 1)
      )
    },


    machines()  {return unique_values(this.all_wus, 'machine')},
    projects()  {return unique_values(this.all_wus, 'project')},
    cores()     {return unique_values(this.all_wus, 'core')},
    oses()      {return unique_values(this.all_wus, 'os_title')},
    states()    {return unique_values(this.all_wus, 'state')},
    resources() {return unique_values(this.all_wus, 'resources')},
    tpf_min()   {return this.format_tpf(array_min(this.wus, 'tpf_secs'))},
    tpf_max()   {return this.format_tpf(array_max(this.wus, 'tpf_secs'))},
    tpf_avg()   {return this.format_tpf(array_avg(this.wus, 'tpf_secs'))},
    ppd_min()   {return format_ppd(array_min(this.wus, 'ppd_value'))},
    ppd_max()   {return format_ppd(array_max(this.wus, 'ppd_value'))},
    ppd_avg()   {return format_ppd(this.historical_stats.ppd)},

    historical_stats() {
      let points    = 0
      let count     = 0
      let estimated = 0
      let first     = undefined
      let last      = undefined

      for (let unit of this.wus) {
        let credit = unit.unit.credit
        let known  = Number.isFinite(credit) && 0 < credit

        // Credited points count whatever the result, a PPD estimate only for
        // a credited unit with a run time, a known 0 not at all.
        if (!known && (credit === 0 || unit.state != 'CREDITED')) continue

        let ppd     = unit.ppd_raw
        let seconds = unit.run_time_secs

        if (!known && (!isFinite(ppd) || !isFinite(seconds) || seconds <= 0))
          continue

        points += Number.isFinite(credit) ? credit : ppd * seconds / 86400
        if (!Number.isFinite(credit)) estimated++
        count++

        // Determine the wall-clock period covered by the retained history.
        let start = new Date(unit.assign.time).getTime()
        let end   = new Date(unit.unit.end_time).getTime()

        // Older/incomplete history may not contain end_time.
        if (!isFinite(end) && isFinite(start)) end = start + seconds * 1000
        if (isFinite(start) && (!first || start < first)) first = start
        if (isFinite(end) && (!last || last < end)) last = end
      }

      if (!count) return {credit: 0}

      let period = 0
      let days   = parseFloat(this.filter.days)

      // If "Within" is selected, that is the requested observation period.
      // This correctly includes idle time within that period.
      if (this.filter.days !== '' && isFinite(days) && 0 < days)
        period = days * 86400

      // Otherwise use the span of the locally retained matching history.
      else if (first != undefined && last != undefined && first < last)
        period = (last - first) / 1000

      return {
        ppd:    period ? Math.round(points * 86400 / period) : undefined,
        credit: points,
        count,
        estimated,
      }
    },


    // The help texts tell whether the values are still estimates
    ppd_help() {
      let total = this.wus.length
      let count = this.wus.filter(unit => unit.ppd_final == undefined).length

      if (count == total)
        return 'Estimated average, min and max over the selected period, ' +
          'calculated from locally stored work unit PPD estimates and run ' +
          'times. This is not based on the actual credit awarded.'

      let text = 'Average, min and max over the selected period, calculated ' +
        'from '

      if (!count)
        return text + 'the points credited to locally stored work units and ' +
          'their run times.'

      return text + 'locally stored work unit PPD and run times. ' +
        still_estimated(count, total)
    },


    credit_help() {
      let {count, estimated} = this.historical_stats

      if (!count || estimated == count)
        return 'Estimated points calculated from locally stored PPD ' +
          'estimates and work unit run times. This may differ from the ' +
          'actual credit awarded by Folding@home.'

      if (!estimated)
        return 'Points credited by Folding@home for the selected work units.'

      return "Points credited by Folding@home where a work unit's credit is " +
        'known, else estimated from its locally stored PPD estimate and run ' +
        'time. ' + still_estimated(estimated, count)
    },


    credit_estimated_sum() {
      return Math.round(this.historical_stats.credit).toLocaleString()
    },
  },


  created() {this.default_filter = Object.assign({}, this.filter)},


  mounted() {
    this.$machs.wus_enable(true)
    this.stats_observer = new ResizeObserver(this.on_stats_resize)
    this.stats_observer.observe(this.$refs.stats)
    this.stats_observer.observe(this.$el.querySelector('.view-header'))
    this.stats_observer.observe(this.$refs.units)
    this.place_headers()
    window.addEventListener('resize', this.on_stats_resize)
    document.addEventListener('keydown', this.on_key)
  },


  unmounted() {
    this.stats_observer.disconnect()
    window.removeEventListener('resize', this.on_stats_resize)
    document.removeEventListener('keydown', this.on_key)
  },


  methods: {
    reset() {Object.assign(this.filter, this.default_filter)},
    format_tpf(tpf) {return tpf ? this.$util.time_interval(tpf) : '???'},


    stats_stuck() {
      let header = this.$el.querySelector('.view-header')
      return !!this.stats_offset && this.$refs.stats.getBoundingClientRect()
        .top < header.getBoundingClientRect().bottom
    },


    toggle_stats() {
      // An open help balloon locks scrolling, close it first
      let overlay = [...this.$refs.stats.querySelectorAll('.help-overlay')]
        .find(e => e.getClientRects().length)
      if (!overlay) return this.flip_stats()
      overlay.click()
      this.$nextTick(this.flip_stats)
    },


    flip_stats() {
      let stuck = this.stats_stuck()
      let y = window.scrollY
      this.stats_collapsed = !this.stats_collapsed

      try {
        localStorage.setItem('fah-wus-stats-collapsed', this.stats_collapsed)
      } catch (e) {}

      this.$nextTick(() => {
        this.on_stats_resize()

        // Expanded filters that no longer stick are shown at the page top
        if (!this.stats_collapsed && !this.stats_offset)
          window.scrollTo(window.scrollX, 0)

        // The column headers follow a stuck block, so undo scroll anchoring
        // to keep the rows under them in place
        else if (stuck && this.stats_offset && window.scrollY != y)
          window.scrollTo(window.scrollX, y)
      })
    },


    on_toggle_key(e) {
      if (e.ctrlKey || e.altKey || e.shiftKey || e.metaKey) return
      e.preventDefault()
      if (!e.repeat) this.toggle_stats()
    },


    // The stats stay under the page header only if that leaves room for the
    // column headers and six rows, and no history wider than the page scrolls
    // past beside them.  Skipped while the page is kept alive but not shown.
    on_stats_resize() {
      let stats = this.$refs.stats
      if (!stats.isConnected) return

      let height = stats.getBoundingClientRect().height
      let header = this.$el.querySelector('.view-header')
        .getBoundingClientRect().height
      let units = this.$refs.units
      let row = units.firstElementChild.getBoundingClientRect().height
      let box = units.parentElement
      let wide = getComputedStyle(box).overflowX == 'visible' &&
        box.getBoundingClientRect().width + 1 < units.scrollWidth
      let sticky = !wide && header + height + 7 * row <= window.innerHeight

      // Column headers 1px under the stats as under the page header
      let offset = sticky ? height - 1 : 0
      if (offset == this.stats_offset) return
      this.stats_offset = offset
      this.place_headers()
    },


    // Only the column headers get the offset, on the page it would restyle
    // every history cell.  They are observed because their widths follow the
    // history's, which decides whether the stats stick.
    place_headers() {
      let offset = this.stats_offset + 'px'
      let top = `calc(var(--view-header-height, 1px) - 1px + ${offset})`
      let cells = this.$refs.units.querySelectorAll(':scope > .unit-header')
      for (let e of cells) {
        e.style.top = top
        this.stats_observer.observe(e)
      }
    },


    // Only a focus the Tab key moves is brought into view below.  On document,
    // the key may come from the body.
    on_key(e) {
      if (e.key != 'Tab' || e.altKey || e.ctrlKey || e.metaKey) return
      if (!this.$el.isConnected) return
      this.tabbing = true
      setTimeout(() => this.tabbing = false)
    },


    // Brings a row focused by Tab out from under the stuck stats and column
    // headers
    on_row_focus(e) {
      let tabbing = this.tabbing
      this.tabbing = false
      if (!tabbing || !this.stats_offset) return
      let header = this.$refs.units.firstElementChild
      let dy = e.target.getBoundingClientRect().top -
        header.getBoundingClientRect().bottom
      if (dy < 0) window.scrollBy(0, dy)
    },
  }
}
</script>

<template lang="pug">
.wus-view.page-view
  MainHeader

  .view-body
    .stats-block(ref="stats", :class="{'stats-sticky': stats_offset}")
      .stats-title
        HelpBalloon.header-title(name="Work Unit Stats"): p.
          Filter Work Units to compute stats on different groups of units.

        .header-title(v-if="filtered") ({{wus.length}} of {{all_wus.length}})

        Button.button-icon(role="button", tabindex="0",
          :icon="stats_collapsed ? 'chevron-down' : 'chevron-up'",
          :title="(stats_collapsed ? 'Show' : 'Hide') + ' Work Unit stats'",
          :aria-expanded="String(!stats_collapsed)", @click="toggle_stats",
          @keydown.enter.space="on_toggle_key")

      table.view-table.wu-filters(v-show="!stats_collapsed")
        thead
          tr
            th Machine
            th Project
            th Core
            th OS
            th State
            th Resources
            th Within
            th Complete
            th.actions Actions

        tbody
          tr
            td
              select(v-model="filter.machine")
                option(value="Any") Any
                option(v-for="machine in machines",
                  :value="machine") {{machine}}

            td
              select(v-model="filter.project")
                option(value="Any") Any
                option(v-for="project in projects",
                  :value="project") {{project}}

            td
              select(v-model="filter.core")
                option(value="Any") Any
                option(v-for="core in cores", :value="core") {{core}}

            td
              select(v-model="filter.os")
                option(value="Any") Any
                option(v-for="os in oses", :value="os") {{os}}

            td
              select(v-model="filter.state")
                option(value="Any") Any
                option(v-for="v in states", :value="v") {{v}}

            td
              select(v-model="filter.resources")
                option(value="Any") Any
                option(v-for="r in resources", :value="r") {{r}}

            td(title="Only include units within this number of days.")
              input(v-model="filter.days", type=number, placeholder="days",
                :class="{error: !isFinite(filter.days)}")

            td(title="Only include completed units.")
              input(type="checkbox", v-model="filter.complete")

            td.actions
              span
                Button.button-icon(icon="refresh", @click="reset",
                  title="Reset stats filter")

      p(v-if="!wus.length", v-show="!stats_collapsed") No matching work units.
      table.view-table.wu-stats(v-else, v-show="!stats_collapsed")
        thead
          tr
            th
            th Average
            th Min
            th Max

        tbody
          tr(title="Time Per Frame. Time to complete 1% of the unit.")
            th
              HelpBalloon(name="TPF"): p Time Per Frame
            td {{tpf_avg}}
            td {{tpf_min}}
            td {{tpf_max}}

          tr(title="Points Per Day")
            th
              HelpBalloon(name="PPD"): p {{ppd_help}}

            td {{ppd_avg}}
            td {{ppd_min}}
            td {{ppd_max}}

          tr
            th
              HelpBalloon(name="Estimated Credit"): p {{credit_help}}
            td(colspan="3") {{credit_estimated_sum}}

      HelpBalloon.header-title(name="Recent Work Unit History"): p.
        A log of recent work WUs completed by your machines.

    .units-view(ref="units", @focusin="on_row_focus",
      :style="Unit.get_column_grid_style(columns, ' 1fr')")
      UnitHeaders(:columns="columns") Info

      UnitsView(:units="wus", :columns="columns", v-slot="{unit}")
        Button.button-icon(icon="info-circle",
          :route="`/unit/${unit.id}`", title="View Work Unit details")
</template>

<style lang="stylus">
.wus-view
  .view-body
    .stats-block
      display flex
      flex-direction column
      gap var(--gap)
      // Opaque over the gaps above and below, rows do not show through.  Wide
      // enough for the table edges, so its text keeps subpixel antialiasing,
      // and 1px short of the column headers' top border.
      margin calc(var(--gap) * -1) -2px calc(1px - var(--gap))
      padding var(--gap) 2px calc(var(--gap) - 1px)
      background var(--body-bg)

      .stats-title
        display flex
        align-items center
        gap var(--gap)

        > .button
          margin-left auto

      &.stats-sticky
        position sticky
        top calc(var(--view-header-height, 1px) - 1px)
        z-index 2

        // An open help balloon goes over the page header.  Its fixed parts
        // are placed in the block, else they miss the sticky offset.
        &:has(.help-balloon > span)
          z-index 11
          contain layout
          // Clear of the page header's bottom border
          background linear-gradient(transparent 1px, var(--body-bg) 0)

          .help-overlay
            inset -100vh -100vw
            width auto
            height auto

    .wu-filters
      td
        padding 0

        select, input
          width 100%
          border-radius 0

      .actions
        text-align center

      td.actions
        padding 0 var(--gap)

    .wu-stats
      td, th
        text-align right

      tr > :not(:first-child)
        width 33%

    .units-view
      isolation isolate

      > .unit-header
        position sticky
        // 1px under the header, no gap at fractional display scales
        top calc(var(--view-header-height, 1px) - 1px)
        z-index 1
        box-shadow 0 1px var(--table-border-color)

      a
        scroll-margin-top 3em
</style>
