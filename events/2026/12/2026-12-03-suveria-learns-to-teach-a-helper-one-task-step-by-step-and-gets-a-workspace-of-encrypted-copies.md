---
id: 2026-12-03-suveria-learns-to-teach-a-helper-one-task-step-by-step-and-gets-a-workspace-of-encrypted-copies
type: action
date: 2026-12-03 21:35
matters: suveria, personal-assistant, way-of-working
parents: 2026-12-02-the-trial-package-learns-the-office-client-list-and-is-measured-on-independent-texts
by: Claude (Opus 5.5 and Fable 5.2, Programmer session); patches written by Codex and checked by the Programmer session
sources: Claude/pamiec/sesje/programista.md (entries of 2 and 3 December 2026); Research/suveria-dom-2026-11-10/PROJEKT-KURS-ZADANIA-2026-12-03.md; Research/suveria-dom-2026-11-10/tester-windows/astra/paczka-1/kurs-zadania/ (requests and reports of 3 December 2026); Research/suveria-dom-2026-11-10/tester-windows/astra/paczka-1/bomby-zegarowe/odp1/raport.txt
accuracy: day
published: 2026-12-08
---

## EN

### Suveria learns how a person can teach a helper one task step by step, and gets a workspace of encrypted copies

On 3 December 2026 the founder described what a possible first tester outside the foundation needs most: to teach the program's helper small, repeatable tasks one step at a time, the way people learn to drive, until the person decides the helper can do the task alone. The same evening this idea became working code in the trial program, as add-ons that are switched off by default.

We are preparing the trial program above all as an environment that hides names of people, companies and addresses before content is sent to a model, also when the connection to the model itself is considered private. It is one more level of protection.

**The course (works in tests).** A task has a written card: what it is for, the steps, the rules and what not to do. The helper tries the task, the person sees what will be sent before anything leaves the computer, and later says how it went. The first task is "one thing now": from the person's open matters the helper proposes one thing to do now and says why; afterwards the person tells it what they actually did. From these assessments the person can add a rule to the card, always shown as a change to accept or reject, and can return to any earlier version of the card. The program counts hits and streaks. It offers to raise the helper's level only when the numbers allow it, and the level changes only after the person confirms. A correction after the fact lowers the level, and every change of the card starts the count again. No level removes the preview and consent before data is sent.

**The workspace of copies (works in tests, not yet used by a person).** The person chooses files or a whole folder in the browser. The program keeps encrypted copies of them and shows them as folders. It never opens paths on the person's disk, so the originals stay untouched. A finished result leaves the workspace only when the person downloads it. A plan of changes (new folders, moving, renaming, a new text or a CSV table) is checked and tried out as a whole before anything is saved. The person then sees it as a list of differences and confirms it, and the program saves it as one change that can be undone. Connecting the plan to the helper's course is the next step and is still a project.

A version with the first part of the course was prepared the same evening for the founder's own computer and is waiting to be installed. Most of the code was written by Codex in short steps, each checked separately. The Programmer session ran the tests again after every step. Full runs on a Windows test station found two oversights in the new tests, one program message with a word that the program's own name recognition flagged, and one place where the program did not retry when a folder was briefly locked. All four were fixed the same evening. Whether a person outside the foundation can really teach a task this way is still a hypothesis. The first trial with such a person is planned for 13 December.

Earlier that day we looked for tests whose result depends on the calendar date. One had already turned red on 3 December without any change in the program, and four more would have turned red by themselves between 4 and 7 December. All five were fixed so that they no longer depend on the day they are run.

## PL

### Suveria uczy się, jak osoba może krok po kroku nauczyć pomocnika jednego zadania, i dostaje pracownię szyfrowanych kopii

3 grudnia 2026 fundator opisał, czego najbardziej potrzebuje potencjalny pierwszy tester spoza fundacji: uczyć pomocnika w programie drobnych, powtarzalnych zadań krok po kroku, tak jak ludzie uczą się jeździć samochodem, aż osoba uzna, że pomocnik może robić to zadanie sam. Tego samego wieczoru ten pomysł stał się działającym kodem w programie próbnym, jako dodatki domyślnie wyłączone.

Program próbny przygotowujemy przede wszystkim jako środowisko, które ukrywa nazwiska, nazwy firm i adresy, zanim treść zostanie wysłana do modelu, także wtedy, gdy samo połączenie z modelem uznaje się za prywatne. To kolejny poziom zabezpieczenia.

**Kurs (działa w testach).** Zadanie ma spisaną kartę: po co jest, jakie ma kroki, zasady i czego nie robić. Pomocnik próbuje wykonać zadanie, osoba widzi, co zostanie wysłane, zanim cokolwiek opuści komputer, a później mówi, jak poszło. Pierwsze zadanie to „jedna rzecz teraz”: spośród otwartych spraw osoby pomocnik proponuje jedną rzecz do zrobienia teraz i mówi dlaczego; później osoba mówi mu, co naprawdę zrobiła. Na podstawie tych ocen osoba może dopisać zasadę do karty, zawsze pokazaną jako zmiana do przyjęcia albo odrzucenia, i może wrócić do każdej wcześniejszej wersji karty. Program liczy trafienia i serie. Proponuje podniesienie stopnia pomocnika dopiero wtedy, gdy pozwalają na to liczby, a stopień zmienia się dopiero po potwierdzeniu osoby. Poprawka po fakcie obniża stopień, a każda zmiana karty zaczyna liczenie od nowa. Żaden stopień nie znosi podglądu i zgody przed wysłaniem danych.

**Pracownia kopii (działa w testach, jeszcze nie używana przez osobę).** Osoba wybiera w przeglądarce pliki albo cały folder. Program przechowuje ich zaszyfrowane kopie i pokazuje je jako foldery. Nigdy nie otwiera ścieżek na dysku osoby, więc oryginały zostają nietknięte. Gotowy wynik opuszcza pracownię tylko wtedy, gdy osoba go pobierze. Plan zmian (nowe foldery, przeniesienie, zmiana nazwy, nowy tekst albo tabela CSV) jest sprawdzany i przymierzany w całości, zanim cokolwiek zostanie zapisane. Osoba widzi go potem jako listę różnic i potwierdza, a program zapisuje go jako jedną zmianę, którą da się cofnąć. Połączenie planu z kursem pomocnika to następny krok i na razie jest projektem.

Wersja z pierwszą częścią kursu została tego samego wieczoru przygotowana dla komputera fundatora i czeka na instalację. Większość kodu napisał Codex w krótkich krokach, z których każdy był sprawdzany osobno. Sesja Programisty po każdym kroku uruchamiała testy jeszcze raz. Pełne przebiegi na stanowisku próbnym z Windows znalazły dwa niedopatrzenia w nowych testach, jeden komunikat programu ze słowem, które własne rozpoznawanie nazwisk programu oznaczało do ukrycia, i jedno miejsce, w którym program nie ponawiał próby, gdy folder był chwilowo zablokowany. Wszystkie cztery poprawiliśmy tego samego wieczoru. Czy osoba spoza fundacji naprawdę nauczy pomocnika zadania w ten sposób, to wciąż hipoteza. Pierwsza próba z taką osobą jest zaplanowana na 13 grudnia.

Wcześniej tego dnia szukaliśmy testów, których wynik zależy od daty w kalendarzu. Jeden zrobił się czerwony już 3 grudnia bez żadnej zmiany w programie, a cztery kolejne zrobiłyby się czerwone same między 4 a 7 grudnia. Wszystkie pięć poprawiliśmy tak, żeby nie zależały od dnia uruchomienia.
