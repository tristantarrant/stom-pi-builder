# stom-pi-data

Our own metadata overrides for the plugin build. `build.sh` looks for a
directory named after an installed bundle (`data/stom-pi-data/plugins/<Bundle>.lv2/`)
and merges it into the staged LV2 bundle.

Unlike the upstream data submodules (`mod-lv2-data`, `lv2-data-creative-commons`),
which are merged with no-clobber so a stale TTL cannot desync a freshly built
`.so`, this tree is **authoritative for the GUI**: `modgui.ttl` and `modgui/`
replace whatever the plugin's `make install` produced. Files without a GUI
role are still merged with no-clobber, and `build.sh` adds the missing
`rdfs:seeAlso <modgui.ttl>` link to the bundle manifest so the web UI (lilv)
picks the GUI up.

When writing a `modgui.ttl`, number the `modgui:port` entries `lv2:index 0..N-1`
in order. That index is the position in the GUI port list, not the plugin's LV2
port index; libmod_utils stores them in an array of that size and drops anything
out of range. The `lv2:symbol` is what binds the GUI control to the plugin port.

## Contents

All of these upstream bundles ship an incomplete GUI: a modgui.ttl with no
assets, no GUI reference at all, or only old-style assets the current web UI
cannot load. Two MIDI bundles additionally shipped a manifest that never
referenced `modgui.ttl`.

- `switchbox_1-2` (SwitchBox2), `switchbox_1-2_st`, `switchbox_2-1`,
  `switchbox_2-1_st`, `midi-switchbox_*` — mod-utilities / mod-midi-utilities.
  Except SwitchBox2 (GPL-2.0-or-later, assets from mod-utilities), assets come
  from `lv2-data-creative-commons` (CC BY-NC-ND 4.0); see each `license.txt`.
- `mod-volume`, `mod-volume-2x2` — mod-volume-lv2 (GPL-2.0-or-later); assets
  from `mod-lv2-data` (`plugins-fixed`).
- `AudioToCVPitch` — DISTRHO PitchTrackingSeries; assets from
  `lv2-data-creative-commons` (CC BY-NC-ND 4.0); see `license.txt`.
- `MOD-CabinetLoader` — mod-cabsim-IR-loader; full bundle (manifest + DSP TTL +
  modgui) from `mod-lv2-data` (`plugins-fixed`).
- `gxmetal_amp`, `gxmetal_head` — guitarix combo-style GUIs from
  `mod-lv2-data` (`plugins/`). Upstream installs them without a modgui.ttl and
  does not reference one from the manifest.
- `gx_w20`, `gx_mxrdist` — guitarix boxy GUIs generated with the builder's
  `modgui-resources` (upstream ships no modgui for these).
- `Neuralrack` — brummer10 NeuralRack. Boxy GUI generated with the builder's
  resources; the pedal exposes `Knob0`–`Knob7`, the remaining routing/utility
  controls stay in the host parameter panel.
- `mod-neural-amp` — MOD Neural Amp. Boxy GUI generated with the builder's
  resources; the pedal exposes model, input gain, the EQ and master controls.
