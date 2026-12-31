# ROADMAP — Sample16

SMPL-16: Flutter sampler se 16 pady (flutter_soloud, record, Riverpod, Hive) pro iOS a Android.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: udržované (appka hotová, release pipeline a ikona hotové)
- Poslední commit 2026-11-22
- Sdílené balíčky: žádné; chybí Ol1n Pass, telemetrie, žádost o hodnocení

## Zbývá

- [ ] Implementační checklist v `Prompts/00-PLAN-init.md` (24 nezaškrtnutých bodů) je zastaralý: modely, providery, audio engine, nahrávání, editor slotu, waveform, pitch/speed, transport i persistence v kódu existují
- [ ] Povinná výbava každé appky chybí: `ol1n_pass`, `ol1n_telemetry`, `ol1n_liveops` (v `pubspec.yaml` nejsou), `docs/` s privacy/support a olin.now stránka (`stores.md`, skill `setup-flutter-app` §6)
- [ ] V katalogu Passu je `smpl16` bez `pass_since` (`Pass/catalog/apps.json`)
- [ ] Otevřené otázky plánu: pitch engine (soloud vs. ffmpeg), real-time trim, max slotů, BPM sync (v0.1 bez), formát nahrávání (WAV) (`Prompts/00-PLAN-init.md` „Otevřené otázky“; neověřeno, co už rozhodnuto)
- [ ] Testy: jen `widget_test.dart` a screenshot harness; žádné testy audio enginu

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
