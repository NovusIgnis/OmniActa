---
id: 2026-12-16-the-update-to-alfa-16-does-not-install-because-the-test-skipped-the-old-versions-code
type: mistake
date: 2026-12-16 21:18
matters: suveria, way-of-working
parents: 2026-12-12-the-update-to-alfa-6-rolls-back-twice-on-the-founders-computer
by: Claude (Opus 5.5, Programmer session); error reported by the founder
sources: Claude/pamiec/sesje/programista.md (entries of 16-17 December 2026); github.com/NovusIgnis/suveria-zabezpieczenia (releases v0.4.0-alfa.16 and v0.4.0-alfa.17)
status: fixed
detected: 2026-12-16 21:18 (founder, update on his own computer)
fix_plan: 2026-12-16 (release alfa.17)
fixed: 2026-12-17 00:23 (alfa.17 offered to the founder; his check later that day found it working, with remarks)
responsible: Claude (Programmer session, releases of Suveria)
check_by: every following release (an update test that runs the code of the two previous releases)
accuracy: exact
published: 2026-12-22
---

## EN

### The update to alfa.16 does not install, because the test before the release skipped the old version's code

**What happened.** On 16 December 2026 at 21:14 release alfa.16 was offered to the founder. At 21:18 he reported that the update had gone back to alfa.15 three times without giving a reason. A minute later the session reproduced the error on the workshop computer with the real release files.

**Consequences.** The founder stayed on alfa.15 until the next release. Testers never received alfa.16.

**Cause.** During an update the version already installed carries the spending balance over. Alfa.16 brought gateway settings with new levels of thinking, and the code of alfa.15 did not know them, so it refused. The check before the release only swapped the files. It did not run the update through the old version's code. After the error in alfa.6 on 12 December we promised an update test before every release; the test we had did not follow the path a real update takes.

**Fix.** Release alfa.17 uses levels of thinking that older versions accept. A new test takes the files of the two previous releases and runs the update with their own code. It passes for alfa.17 and refuses the step from alfa.15 to alfa.16, so it would have caught this error. It is now a fixed step before a release is given to the founder to sign. From alfa.18 the program also shows a readable reason when an update fails.

**Lesson.** An update is carried out by the old version, so the test has to run the old version too.

## PL

### Aktualizacja do alfa.16 się nie instaluje, bo próba przed wydaniem pominęła kod starej wersji

**Co się stało.** 16 grudnia 2026 o 21:14 wydanie alfa.16 zostało udostępnione fundatorowi. O 21:18 zgłosił, że aktualizacja trzy razy wróciła do alfa.15 bez podania powodu. Minutę później sesja odtworzyła błąd na komputerze pracowni na prawdziwych plikach wydań.

**Skutki.** Fundator został na alfa.15 do następnego wydania. Testerzy nigdy nie dostali alfa.16.

**Przyczyna.** Przy aktualizacji saldo wydatków przenosi wersja już zainstalowana. Alfa.16 przyniosła ustawienia bramy z nowymi poziomami myślenia, a kod alfa.15 ich nie znał, więc odmówił. Kontrola przed wydaniem tylko podmieniała pliki. Nie przeprowadzała aktualizacji przez kod starej wersji. Po błędzie w alfa.6 z 12 grudnia obiecaliśmy próbę aktualizacji przed każdym wydaniem; próba, którą mieliśmy, nie szła drogą prawdziwej aktualizacji.

**Naprawa.** Wydanie alfa.17 używa poziomów myślenia, które starsze wersje przyjmują. Nowy test bierze pliki dwóch poprzednich wydań i przeprowadza aktualizację ich własnym kodem. Dla alfa.17 przechodzi, a przejście z alfa.15 do alfa.16 odrzuca, więc wykryłby ten błąd. Jest teraz stałym krokiem, zanim fundator dostanie wydanie do podpisu. Od alfa.18 program podaje też czytelny powód, gdy aktualizacja się nie uda.

**Wniosek.** Aktualizację wykonuje stara wersja, więc próba też musi uruchamiać starą wersję.
