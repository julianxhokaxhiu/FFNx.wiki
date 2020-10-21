# 1.9.0

Full commit list since last stable release: https://github.com/julianxhokaxhiu/FFNx/compare/1.8.1...1.9.0

## Common

- Allow multiple fallback extensions logic for external_sfx/music/voice
- Allow native D-Pad support for DInput pads. No external tools required.
- Use DirectX APIs for Direct Input gamepads, instead of Windows Multimedia APIs. Now supporting even more gamepads than before!
- Add support for SFX sequential mode: playback every effect sequentially from being to end, and repeat
- Sound, Music and Voice layers now use VGMStream: this greatly improves codec support but also performance while playing
- Allow aspect ratio to be toggled on the fly via shortcuts
- Enhance FFMpeg codec support, adding OPUS, SPEEX, THEORA, VORBIS, WAVPACK and X265 to the current existing list
- Improve GameHacks inputs on Gamepad, try to add a little delay between one input and the other.

## FF7
- Auto-advance message boxes when using voice acting mods.
- Prevent movie skip in certain fields to avoid game crashes.
- Allow custom Battle music replacement in Fields and Worldmap. Lookup order: Battle ID ( eg. `bat_391` ) -> Field Name ( eg. `bat_colne_b3`) -> Default battle music file
- Allow custom Field music replacement. Lookup order: Field ID ( eg. `field_371` ) -> Default field music file
- Various external music fixes to improve fading and volume transitions.
- External SFX files that were supposed to loop, now do loop correctly ( elevator scene for eg. )
- Voice acting volume is now always loud and clear compared to music volume even when on 100%
- Add support for 30 FPS movies or higher framerates
- Speedhack will be auto-disabled when a movie starts to prevent some bugs appearing at the end of it
- Add support for 60FPS in the entire game ( separate mods are still required for a stable gameplay )
- Add new Ambient layer effects in fields

## FF7 Steam
- Everything mentioned in [FF7](#FF7)
- Saves will now be signed immediately once you save the game, instead of when you close it. This will improve reliability in case the game crashes.

## FF8
- Introduce music cross fade when external music is being used.
- Add support for movie skip gamehack
- Add support for battle toggle gamehack
- Add support to skip the credits screen using the movie skip shortcut
- Various external music fixes to improve fading and volume transitions.
- Fix CD-ROM drive detection when the CD has been inserted after the game has already been started.
- Various graphical fixes for some weird glitches appearing in certain scenes
- Fix crash immediately after launching the Italian or Spanish version of the game

## FF8 Steam
- Everything mentioned in [FF8](#FF8)
- `ff8input.cfg` will now be loaded from `Documents\Square Enix\FINAL FANTASY VIII Steam` inheriting the original Steam driver path
