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


export default {
  props: ['gpu', 'id', 'history'],


  computed: {
    devs() {
      let devs = []

      for (const name of ['OpenCL', 'CUDA', 'HIP']) {
        let type  = name.toLowerCase()
        let cinfo = Object.assign({}, this.gpu[type] || {})

        cinfo.name      = name
        cinfo.supported = cinfo.compute
        cinfo.image     = `/images/${cinfo.supported ? '' : 'no-'}${type}.png`

        devs.push(cinfo)
      }

      // NVML is a flag only: GPU telemetry, no compute device
      devs.push({name: 'NVML', supported: !!this.gpu.nvml})

      return devs
    },


    telemetry() {
      if (!this.gpu.telemetry) return []

      let t = Unit.format_gpu_telemetry(this.gpu.telemetry)

      let items = [
        ['PCIe Link',       t.pcie_link],  ['PCIe Max',        t.pcie_max],
        ['GPU Clock',       t.gpu_clock],  ['Memory Clock',    t.mem_clock],
        ['P-State',         t.gpu_pstate], ['Temperature',     t.gpu_temp],
        ['GPU Load',        t.gpu_load],   ['Memory Load',     t.mem_load],
        ['Power',           t.gpu_power],  ['Fans',            t.gpu_fans],
      ].filter(item => item[1])

      let groups = []
      for (let i = 0; i < items.length; i += 2)
        groups.push(items.slice(i, i + 2))

      return groups
    }
  }
}
</script>

<template lang="pug">
fieldset.view-panel.gpu-fieldset
  legend {{id}}
  .info-group
    info-item(label="Description", :content="gpu.description")
    info-item(label="Vendor",      :content="gpu.type")

  .info-group
    info-item(label="Supported", :content="gpu.supported", bool)
    info-item(label="UUID",      :content="gpu.uuid")

  .info-group
    info-item(label="PCI Device ID", :content="'0x' + gpu.device.toString(16)")
    info-item(label="PCI Vendor ID", :content="'0x' + gpu.vendor.toString(16)")

  .info-group(v-for="group of telemetry")
    info-item(v-for="[label, content] of group", :label="label",
      :content="content")

  .gpu-history-link(v-if="history")
    Button(:route="history", text="GPU History", icon="line-chart",
      title="Show the recorded history of this GPU")

  .info-group(v-for="dev of devs")
    info-item(:label="dev.name",
      :content="(dev.supported ? '' : 'un') + 'supported'")

    template(v-if="dev.compute")
      info-item(label="Compute", :content="dev.compute")
      info-item(label="Driver",  :content="dev.driver")
</template>

<style lang="stylus">
.gpu-fieldset .gpu-history-link
  margin var(--gap) 0
</style>
