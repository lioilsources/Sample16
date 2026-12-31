# Sample16

## Účel
SMPL-16: mobilní sampler se 16 pady (Flutter, iOS a Android). Samply se nahrávají mikrofonem nebo importují ze souborů, každý slot má pitch, rychlost a ořez; přehrávání přes `flutter_soloud`.

## Build a test
Flutter projekt je v `smpl16/`:
```
cd smpl16
flutter pub get
flutter analyze --no-fatal-infos   # gate (CI)
flutter test                       # gate (CI)
flutter run -d <device>
SCREENSHOT_DIR=<dir> SCREENSHOT_FONT_DIR=<dir s DejaVuSansMono> flutter test test/screenshots_test.dart   # store screenshoty z widgetů
```
CI: `.github/workflows/ci.yml`; release `release-ios.yml` a `release-android.yml`.

## Mapa
- `smpl16/lib/models/` `SampleSlot`. `providers/` Riverpod (sampler, playback, recording).
- `smpl16/lib/services/` `AudioEngine` (soloud), `RecorderService`, `FileService`, `WaveformService`.
- `smpl16/lib/screens/` hlavní mřížka padů, nahrávání, editor slotu. `widgets/` pad, transport, waveform, slidery.
- `smpl16/lib/theme/` průmyslové tmavé téma. Persistence slotů v Hive.
- `smpl16/assets/icon/` zdroje ikony (`dart run flutter_launcher_icons`).
- `prototype/smpl16.html` webový prototyp (reference), `Prompts/00-PLAN-init.md` původní plán.

## Invarianty
- Bundle id `com.ol1n.smpl16`; Flutter a Android toolchain jsou pinované v CI (Flutter 3.50.x).
- Screenshot test se bez `SCREENSHOT_DIR` přeskočí, takže `flutter test` v CI běží bez fontů.

## Kam dál
`smpl16/README.md`, `Prompts/00-PLAN-init.md` (zastaralý checklist; funkce v kódu hotové).
