GRAVITACIJA VST3 - kaa dabuut gatavu spraudni (bez C++ instalesanas)
1. Izveido bezmaksas kontu github.com un jaunu repozitoriju (New repository).
2. Uzspied "uploading an existing file" un ievelc VISU sīs mapes saturu (ar mapi .github!).
3. Atver cilni Actions -> pagaidi ~10-15 min, kamer build kļust zals.
4. Atver pedejo run -> Artifacts -> lejupielade Gravitacija-VST3-windows-latest (vai macos).
5. Windows: iekopee Gravitacija.vst3 mapi uz C:\Program Files\Common Files\VST3
   Mac: uz /Library/Audio/Plug-Ins/VST3  (ja bloke: Terminal: xattr -cr Gravitacija.vst3)
6. DAW (FL Studio, Ableton, Reaper) -> Rescan plugins.
