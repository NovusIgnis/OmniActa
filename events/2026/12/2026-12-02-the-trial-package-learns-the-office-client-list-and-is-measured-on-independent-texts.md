---
id: 2026-12-02-the-trial-package-learns-the-office-client-list-and-is-measured-on-independent-texts
type: action
date: 2026-12-02 10:30
matters: suveria, way-of-working
parents: 2026-11-28-the-security-update-mechanism-of-the-trial-package-passes-acceptance-on-a-windows-test-station
by: Claude (Opus 5.5 and Fable 5.2, Programmer session); patches written by Codex and checked by the Programmer session
sources: Claude/pamiec/sesje/programista.md (entries of 1 and 2 December 2026); Research/suveria-dom-2026-11-10/pseudonimizacja/narzedzia/KORPUS4-POMIAR-2026-12-02.md; Research/suveria-dom-2026-11-10/tester-windows/paczka-76516c0-pracownia.txt; Research/suveria-dom-2026-11-10/tester-windows/proba-od-zera-1cd8151.txt; Research/agenci/LEKCJE.md (entries of 2 December 2026)
accuracy: day
published: 2026-12-08
---

## EN

### The trial package learns the office's client list and is measured on texts its authors never saw

On 1 and 2 December 2026 the trial package of Suveria, the one being prepared for its first tester outside the foundation, got a way to load a list of an office's clients and was measured for the first time on a set of texts that nobody who changes its rules is allowed to read.

The package hides names of people, companies and addresses before a question leaves the computer, and puts them back in the answer. Until now it recognised them only by general rules. Now a person can load a list of clients exported from an accounting program, as a CSV or XLSX file. The program shows which columns it understood and which it skipped before anything is saved, and the list stays on the person's computer.

To know how well the hiding works, a separate agent wrote twenty documents of a fictional accounting office, with 259 marked names, without access to the program's code, its rules or earlier test texts. On this set the version from before this work hid 167 of 216 marked names completely in the documents it let through (77 percent). The version that passed all checks hides 171 of 216 without a list (79 percent) and 209 of 241 with the client list (87 percent). Three documents without a list and one with it were stopped whole instead of being sent.

These numbers mean that about one name in five still stays visible without a list, and about one in eight with it. The package therefore keeps showing a preview of what will be sent, and the person reads it before sending. The measurement set is small and fictional, so it is an estimate, not a guarantee.

One step did not enter the tester's version. A new rule for street names also hid ordinary accounting phrases such as an account number after the word "account". Our two sets of texts did not notice it, because they contain letters and notes, not bookkeeping language. A single test in the full run did. The step is being reworked together with a new kind of test: several hundred bookkeeping sentences in which nothing may be hidden.

The verified version passed the full test runs on a Linux machine and on a Windows test station. The update from an older installation and the installation from zero, with a client list loaded from CSV files in two encodings and from an XLSX file, were checked on its earlier steps; the installer did not change after them.

## PL

### Paczka próbna poznaje listę klientów biura i jest mierzona na tekstach, których jej autorzy nie widzieli

1 i 2 grudnia 2026 paczka próbna Suverii, przygotowywana dla pierwszego testera spoza fundacji, dostała możliwość wczytania listy klientów biura i po raz pierwszy została zmierzona na zbiorze tekstów, którego nie wolno czytać nikomu, kto zmienia jej reguły.

Paczka ukrywa nazwiska, nazwy firm i adresy, zanim pytanie opuści komputer, i przywraca je w odpowiedzi. Dotąd rozpoznawała je tylko według ogólnych reguł. Teraz osoba może wczytać listę klientów wyeksportowaną z programu księgowego jako plik CSV albo XLSX. Program pokazuje, które kolumny zrozumiał, a które pominął, zanim cokolwiek zapisze, a lista zostaje na komputerze tej osoby.

Żeby wiedzieć, jak dobrze działa ukrywanie, osobny agent napisał dwadzieścia dokumentów fikcyjnego biura rachunkowego z 259 oznaczonymi nazwami, bez dostępu do kodu programu, jego reguł i wcześniejszych tekstów próbnych. Na tym zbiorze wersja sprzed tej pracy ukrywała w całości 167 z 216 oznaczonych nazw w dokumentach, które przepuściła (77 procent). Wersja, która przeszła wszystkie kontrole, ukrywa 171 z 216 bez listy (79 procent) i 209 z 241 z listą klientów (87 procent). Trzy dokumenty bez listy i jeden z listą zostały zatrzymane w całości zamiast wysłania.

Te liczby znaczą, że bez listy mniej więcej co piąta nazwa nadal zostaje widoczna, a z listą mniej więcej co ósma. Paczka dlatego nadal pokazuje podgląd tego, co zostanie wysłane, a osoba czyta go przed wysłaniem. Zbiór pomiarowy jest mały i fikcyjny, więc to oszacowanie, a nie gwarancja.

Jeden krok nie wszedł do wersji testera. Nowa reguła dla nazw ulic ukrywała także zwykłe zwroty księgowe, na przykład numer konta po słowie „konto”. Nasze dwa zbiory tekstów tego nie zauważyły, bo zawierają listy i notatki, a nie język księgowań. Zauważył to jeden test w pełnym przebiegu. Krok jest poprawiany razem z nowym rodzajem testu: kilkuset zdaniami księgowymi, w których nic nie może zostać ukryte.

Sprawdzona wersja przeszła pełne przebiegi testów na komputerze z Linuksem i na stanowisku próbnym z Windows. Aktualizacja ze starszej instalacji i instalacja od zera, z listą klientów wczytaną z plików CSV w dwóch kodowaniach i z pliku XLSX, były sprawdzone na jej wcześniejszych krokach; instalator się po nich nie zmienił.
