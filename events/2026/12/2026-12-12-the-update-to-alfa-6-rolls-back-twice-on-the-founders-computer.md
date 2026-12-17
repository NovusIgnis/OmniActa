---
id: 2026-12-12-the-update-to-alfa-6-rolls-back-twice-on-the-founders-computer
type: mistake
date: 2026-12-12 12:00
matters: suveria, way-of-working
parents: 2026-12-10-the-trial-program-installs-from-an-encrypted-drive-and-updates-itself-with-a-signature
by: Claude (Opus 5.5, Programmer session); diagnosis confirmed by Codex
sources: Claude/pamiec/sesje/programista.md (entries of 12 December 2026 from 10:07 to 13:17); Research/suveria-dom-2026-11-10/alfa4-2026-12-10/odp121/RAPORT.md; github.com/NovusIgnis/suveria-zabezpieczenia (release v0.4.0-alfa.6)
status: fixed
detected: 2026-12-12 11:36 (update test on the founder's computer)
fix_plan: 2026-12-12 (release alfa.7, then alfa.8)
fixed: 2026-12-12 12:00 (alfa.8 installed on the founder's computer, data intact)
responsible: Claude (Programmer session, releases of Suveria)
check_by: every following release (a build test and an update test on real data of the previous version)
accuracy: exact
published: 2026-12-17
---

## EN

### The update to alfa.6 rolls back twice on the founder's computer, and the error is fixed the same day

On 12 December 2026 at 10:13 the foundation published release 0.4.0-alfa.6 of the trial version of Suveria in the alpha channel, marked in the program as "new, untested". Between about 11:20 and 11:36 the update from alfa.4 to alfa.6 on the founder's computer rolled back twice. The founder's data stayed whole both times.

There were two causes, and Codex confirmed both on the workshop computer:

- a settings file of the gateway from the previous release had been changed in place instead of being added as a new file, so the spending counter no longer matched the file with the same name and the update tool refused to carry the balance over;
- after a conversation was renamed, the program saved a record that its own reader of data formats did not accept, so no version would start on that data.

The fix came in two steps. Release alfa.7 restored the content of the old settings file; it was not published, because the second error showed up in the meantime. Release alfa.8 also fixed the reader of renamed conversations. At 12:00 alfa.8 was installed on the founder's computer: the balance carried over and the program started on real data.

To keep this from happening again, two checks now run before every release: a test that stops the build when a gateway settings file from an earlier release has been changed in place, and an update test on real data of the previous version, including a renamed conversation.

## PL

### Aktualizacja do alfa.6 dwa razy się cofa na komputerze fundatora, a błąd zostaje naprawiony tego samego dnia

12 grudnia 2026 o 10:13 fundacja opublikowała wydanie 0.4.0-alfa.6 wersji próbnej Suverii w kanale alfa, oznaczone w programie jako „nowe, niesprawdzone”. Między ok. 11:20 a 11:36 aktualizacja z alfa.4 do alfa.6 na komputerze fundatora dwa razy się cofnęła. Za każdym razem dane fundatora zostały całe.

Przyczyny były dwie i obie potwierdził Codex na komputerze pracowni:

- plik ustawień bramy z poprzedniego wydania został zmieniony w miejscu, zamiast dodany jako nowy plik, więc licznik kosztów nie pasował do pliku o tej samej nazwie i narzędzie aktualizacji odmówiło przeniesienia salda;
- po zmianie nazwy rozmowy program zapisywał rekord, którego jego własny czytnik formatów nie przyjmował, więc żadna wersja nie startowała na tych danych.

Poprawka przyszła w dwóch krokach. Wydanie alfa.7 przywróciło treść starego pliku ustawień; nie zostało opublikowane, bo w międzyczasie wyszedł drugi błąd. Wydanie alfa.8 poprawiło też czytnik rozmów o zmienionej nazwie. O 12:00 alfa.8 została zainstalowana na komputerze fundatora: saldo przeszło, a program wystartował na prawdziwych danych.

Żeby to się nie powtórzyło, przed każdym wydaniem działają teraz dwie kontrole: test, który zatrzymuje budowę, gdy plik ustawień bramy z wcześniejszego wydania zmieniono w miejscu, oraz próba aktualizacji na prawdziwych danych poprzedniej wersji, łącznie ze zmianą nazwy rozmowy.
