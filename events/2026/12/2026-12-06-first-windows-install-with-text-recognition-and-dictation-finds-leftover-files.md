---
id: 2026-12-06-first-windows-install-with-text-recognition-and-dictation-finds-leftover-files
type: action
date: 2026-12-06 12:55
matters: suveria, way-of-working
parents:
by: Claude (Opus 5.5, Programmer session)
sources: Claude/pamiec/sesje/programista.md (6.12.2026, 10:16–12:55); Research/suveria-dom-2026-11-10/tester-windows/paczka-af01bc2-ODBIOR-ZBIORCZY.txt; Research/suveria-dom-2026-11-10/tester-windows/paczka-8be3ef0-ODBIOR-ZBIORCZY.txt
accuracy: day
published: 2026-12-08
---

## EN

### First Windows installation with text recognition and dictation finds leftover files

On 6 December 2026 the test package of Suveria for Windows was built for the first time together with two optional local add-ons: reading text from scans and photos, and dictation. Both run only on the person's computer. Until then the add-ons had been checked on Linux only.

The full acceptance run on a real Windows computer found one error in the program: uninstalling removed the program but left the add-on folders, about 300 MB, on the disk. Uninstalling now removes them every time, together with any leftovers of an interrupted copy, while the person's data stays as before. Two other red checks came from our own test tools, not from the program, and were corrected as well. One of them had silently used an old recording when a matching one was missing; it now stops with a clear message instead.

The second full run passed without a single red result: installation, update from an older package and uninstallation (419 checks), the security trials on Windows 10 and 11, and the security and network tests. The add-ons remain trial features, off by default.

## PL

### Pierwsza instalacja na Windows z odczytem skanów i dyktowaniem znajduje pozostawione pliki

6 grudnia 2026 paczkę testową Suverii dla Windows po raz pierwszy zbudowano razem z dwoma opcjonalnymi dodatkami działającymi lokalnie: odczytem tekstu ze skanów i zdjęć oraz dyktowaniem. Oba działają tylko na komputerze osoby. Wcześniej dodatki sprawdzano tylko na Linuksie.

Pełny odbiór na prawdziwym komputerze z Windows znalazł jeden błąd programu: odinstalowanie usuwało program, ale zostawiało na dysku foldery dodatków, około 300 MB. Teraz odinstalowanie usuwa je zawsze, razem z resztkami przerwanego kopiowania, a dane osoby zostają jak dotąd. Dwie inne czerwone kontrole wynikały z naszych narzędzi testowych, nie z programu, i też zostały poprawione. Jedno z nich po cichu używało starego nagrania, gdy brakowało pasującego; teraz zatrzymuje się z jasnym komunikatem.

Drugi pełny przebieg przeszedł bez jednego czerwonego wyniku: instalacja, aktualizacja ze starszej paczki i odinstalowanie (419 kontroli), próby zabezpieczeń na Windows 10 i 11 oraz testy zabezpieczeń i sieci. Dodatki pozostają funkcjami próbnymi, domyślnie wyłączonymi.
