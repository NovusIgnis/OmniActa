---
id: 2026-12-20-the-update-to-alfa-19-fails-on-windows-and-alfa-20-repairs-it
type: mistake
date: 2026-12-20 14:47
matters: suveria, way-of-working
parents: 2026-12-20-releases-alfa-14-to-alfa-19-go-to-the-founder-first-and-let-a-person-choose-models, 2026-12-16-the-update-to-alfa-16-does-not-install-because-the-test-skipped-the-old-versions-code
by: Claude (Opus 5.5, Programmer session); error reported by the founder, fix reviewed by Neon
sources: Claude/pamiec/sesje/programista.md (entries of 20-21 December 2026); github.com/NovusIgnis/suveria-zabezpieczenia (releases v0.4.0-alfa.19 and v0.4.0-alfa.20)
status: fixed
detected: 2026-12-20 14:47 (founder, update on Windows)
fix_plan: 2026-12-20 (release alfa.20)
fixed: 2026-12-21 18:03 (alfa.20 released to testers; update on Windows confirmed by the founder at 18:05)
responsible: Claude (Programmer session, releases of Suveria)
check_by: every following release (build tests of the Windows scripts); a full update test on real Windows is still to be added
accuracy: exact
published: 2026-12-22
---

## EN

### The update to alfa.19 fails on Windows, and alfa.20 repairs it the next day

**What happened.** On 20 December 2026 at 14:44 release alfa.19 went to testers. Three minutes later the founder reported that the update did not install on Windows. The installer stopped while making the full copy of the data and went back to alfa.18. The same error affected new installations of alfa.19 on Windows. Fedora was not affected.

**Consequences.** The founder's data stayed whole. The evidence that alfa.18 uses to check the confidential service expired on 21 December at 01:00. From then until alfa.20 came out at 18:03, Kimi and DeepSeek refused to work on Windows.

**Cause.** PowerShell, the language of the Windows installer, does not distinguish upper and lower case in names. A new variable had the same name as an existing parameter except for one capital letter, and overwrote it. Our tests of the Windows scripts should have caught this, but the workshop computer had no PowerShell, so they were skipped without any warning. Nobody ran the update on real Windows before the release.

**Fix.** Alfa.20 is alfa.19 with this one correction. PowerShell is now installed on the workshop computer, and the build refuses to start without it. A new test looks for this kind of name clash: it fails on alfa.19 and passes on alfa.20. The founder confirmed the update on Windows on 21 December at 18:05.

**Lesson.** A skipped test has to stop the build, not pass in silence. One gap remains open: we still have no full update test on real Windows before a release. It is entered in the register of changes.

## PL

### Aktualizacja do alfa.19 nie udaje się na Windows, a alfa.20 naprawia to następnego dnia

**Co się stało.** 20 grudnia 2026 o 14:44 wydanie alfa.19 trafiło do testerów. Trzy minuty później fundator zgłosił, że aktualizacja nie instaluje się na Windows. Instalator zatrzymał się przy pełnej kopii danych i wrócił do alfa.18. Ten sam błąd dotyczył nowych instalacji alfa.19 na Windows. Fedory nie dotyczył.

**Skutki.** Dane fundatora zostały całe. Dowody, którymi alfa.18 sprawdza usługę poufną, wygasły 21 grudnia o 01:00. Od tej chwili do wydania alfa.20 o 18:03 Kimi i DeepSeek odmawiały pracy na Windows.

**Przyczyna.** PowerShell, czyli język instalatora na Windows, nie odróżnia w nazwach wielkich i małych liter. Nowa zmienna nazywała się tak samo jak istniejący parametr, z różnicą jednej wielkiej litery, i go nadpisała. Nasze testy skryptów Windows powinny to wykryć, ale na komputerze pracowni nie było PowerShella, więc były pomijane bez ostrzeżenia. Nikt nie przeprowadził aktualizacji na prawdziwym Windows przed wydaniem.

**Naprawa.** Alfa.20 to alfa.19 z tą jedną poprawką. Na komputerze pracowni jest już PowerShell, a budowa bez niego nie rusza. Nowy test szuka takich zderzeń nazw: na alfa.19 nie przechodzi, na alfa.20 przechodzi. Fundator potwierdził aktualizację na Windows 21 grudnia o 18:05.

**Wniosek.** Pominięty test musi zatrzymać budowę, a nie przejść w ciszy. Jedna luka zostaje otwarta: nadal nie mamy pełnej próby aktualizacji na prawdziwym Windows przed wydaniem. Jest wpisana do rejestru zmian.
