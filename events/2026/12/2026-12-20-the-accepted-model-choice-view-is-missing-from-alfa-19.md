---
id: 2026-12-20-the-accepted-model-choice-view-is-missing-from-alfa-19
type: mistake
date: 2026-12-20 12:38
matters: suveria, way-of-working
parents: 2026-12-15-releases-alfa-10-and-alfa-11-add-a-fedora-version-and-a-mail-add-on
by: Claude (Opus 5.5, Programmer session); error noticed by the founder
sources: Claude/pamiec/sesje/programista.md (entries of 17-22 December 2026); Research/suveria-dom-2026-11-10/REJESTR-ZMIAN.md (entry ZM-001)
status: being-fixed
detected: 2026-12-20 12:38 (founder, while checking alfa.19)
fix_plan: the next release of Suveria, the core (planned for the end of December 2026, may move to 1-3 January 2027)
fixed:
responsible: Claude (Programmer session, releases of Suveria)
check_by: release of the core
accuracy: exact
published: 2026-12-22
---

## EN

### The model choice view the founder accepted is missing from alfa.19

**What happened.** On 17 December 2026 the founder accepted a mock-up of a rebuilt view for choosing models, planned for release alfa.19. The order passed on for the work contained only the detailed decisions and left out the rebuild itself. Alfa.19 was built without it. The founder noticed this on 20 December, while checking the release.

**Consequences.** Alfa.19 has the new functions for choosing models, but in the old layout. The founder still decided to give it to testers: without it Kimi and DeepSeek would have stopped working for them the next night, and the missing view took nothing away from what they already had.

**Cause.** Accepted ideas were kept in a list that nobody compared with the order or with the finished release.

**Fix.** Changes now have a register with a number for each one, and a program that checks it. The program refuses to pass on an order that lacks any of the changes planned for a version, and refuses to build a release while one of them is open. On 22 December we found that it skipped changes moved to a later release, and corrected that. The view itself is not ready yet: it is planned for the next release, the core of Suveria.

**Lesson.** The founder's acceptance has to become a numbered item that a program checks. A list that someone has to remember to read is not enough.

## PL

### W alfa.19 brakuje widoku wyboru modeli, który fundator zaakceptował

**Co się stało.** 17 grudnia 2026 fundator zaakceptował makietę przebudowanego widoku wyboru modeli, planowanego na wydanie alfa.19. Zlecenie przekazane do wykonania zawierało tylko decyzje szczegółowe i pomijało samą przebudowę. Alfa.19 powstała bez niej. Fundator zauważył to 20 grudnia, sprawdzając wydanie.

**Skutki.** Alfa.19 ma nowe funkcje wyboru modeli, ale w starym układzie. Fundator mimo to zdecydował o przekazaniu jej testerom: bez niej Kimi i DeepSeek przestałyby u nich działać następnej nocy, a brak widoku niczego im nie odbierał.

**Przyczyna.** Zaakceptowane pomysły były na liście, której nikt nie porównał ani ze zleceniem, ani z gotowym wydaniem.

**Naprawa.** Zmiany mają teraz rejestr, w którym każda dostaje numer, i program, który go sprawdza. Program nie pozwala przekazać zlecenia, w którym brakuje którejś ze zmian zaplanowanych na daną wersję, ani zbudować wydania, dopóki któraś jest otwarta. 22 grudnia zauważyliśmy, że pomijał zmiany przeniesione do późniejszego wydania, i to poprawiliśmy. Sam widok nie jest jeszcze gotowy: jest planowany na następne wydanie, czyli rdzeń Suverii.

**Wniosek.** Akceptacja fundatora musi stać się pozycją z numerem, którą sprawdza program. Lista, o której ktoś musi pamiętać, nie wystarcza.
