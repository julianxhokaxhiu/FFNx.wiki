# 1.10.0

- Milestone: https://github.com/julianxhokaxhiu/FFNx/milestone/3?closed=1
- Full commit list since last stable release: https://github.com/julianxhokaxhiu/FFNx/compare/1.9.0...1.10.0

## Common

- Add support for PBR/NML textures ( https://github.com/julianxhokaxhiu/FFNx/commit/a878d9f7ed4c3a5e833f68ea7758d8417334b3ad )

## FF7

### New features

- Implemented real-time lighting and shadow option ( https://github.com/julianxhokaxhiu/FFNx/pull/227 )
- Added ambient effects support for Battles ( https://github.com/julianxhokaxhiu/FFNx/issues/239 )
- Added ambient fade in/out support for each track customizable through the `config.toml` ( https://github.com/julianxhokaxhiu/FFNx/issues/237 )
- Foot step sound layer. You will be able to hear footsteps when moving Cloud in fields ( https://github.com/julianxhokaxhiu/FFNx/issues/253 )
- New analogue controls when moving Cloud in fields. Much smoother movements when using the Analogue controls ( https://github.com/julianxhokaxhiu/FFNx/pull/274 )
- Added support for Steam achievements ( https://github.com/julianxhokaxhiu/FFNx/pull/283 )
- Enable cached animated textures. HUGE improvement in speed when using external textures using this feature ( https://github.com/julianxhokaxhiu/FFNx/commit/4c116f221b4bd0273b2dc55d28454130374ef847 )

### Fixes

- When removing the vertical centered fields hext, movies were still playing centered. Now this is no more true and they'll work exactly like in vanilla ( https://github.com/julianxhokaxhiu/FFNx/issues/234 )
- Field battle music can be again targeted via ID ( https://github.com/julianxhokaxhiu/FFNx/issues/236 )
- Field centering will now affect message boxes in-game vertically offsetting them ( https://github.com/julianxhokaxhiu/FFNx/issues/235 )
- Tiny Bronco sound stops after first play ( https://github.com/julianxhokaxhiu/FFNx/issues/238 )
- Some fields were slown down by the FPS limiter when using movies in background ( https://github.com/julianxhokaxhiu/FFNx/issues/260 )
- Ambient sounds will pause/resume when pausing the game in battles ( https://github.com/julianxhokaxhiu/FFNx/issues/270 )
- Some SFX effects were looped forever, for example some used by the Ruby Weapon ( https://github.com/julianxhokaxhiu/FFNx/issues/275 )
- SFX Volume set in-game was not affecting the external SFX layer, now it is ( https://github.com/julianxhokaxhiu/FFNx/issues/277 )
- Sometimes the game was crashing when too many audio files were opened at the same time ( https://github.com/julianxhokaxhiu/FFNx/discussions/281 )
- Fix a crash that could happen when the external Music layer is not able to open a file ( https://github.com/julianxhokaxhiu/FFNx/pull/273 )
- Fix a potential memory corruption issue that might happen when converting field model size values in memory. As a side effect the model would display huge when it happens ( https://github.com/julianxhokaxhiu/FFNx/issues/295 )
