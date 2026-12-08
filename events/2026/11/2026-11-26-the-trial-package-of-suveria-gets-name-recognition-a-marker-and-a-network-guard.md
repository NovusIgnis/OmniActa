---
id: 2026-11-26-the-trial-package-of-suveria-gets-name-recognition-a-marker-and-a-network-guard
type: action
date: 2026-11-26 16:00
matters: suveria, way-of-working
parents: 2026-11-24-all-three-promised-providers-answer-through-the-suveria-program
by: Claude (Fable 5.2 and Opus 5.5, Programmer session)
sources: Research/suveria-dom-2026-11-10/pseudonimizacja/PLASTER2-WYNIKI.md; Research/suveria-dom-2026-11-10/tester-windows/SIEC-WYNIKI.md; Research/suveria-dom-2026-11-10/tester-windows/KWOTA-WYNIKI.md; Research/suveria-dom-2026-11-10/tester-windows/MAZAK-WYNIKI.md; Research/suveria-dom-2026-11-10/tester-windows/PLIKI-WYNIKI.md; Research/suveria-dom-2026-11-10/tester-windows/PLAN-INTERFEJS-2026-11-25.md
accuracy: day
published: 2026-12-08
---

## EN

### The trial package of Suveria gets name recognition, a marker and a network guard before its first outside tester

On 25 and 26 November 2026 the trial package of the Suveria prototype for Windows was extended before it goes to its first tester outside the foundation. The founder decided on 26 November that the tester starts only when the package is useful for daily work with documents, even if that takes several more days. Nobody outside the foundation has used the package yet.

What works in tests on Linux and on Windows, on fictitious data:

- A counter of use and cost on the page, tiles with stored instructions, and export of tables to a spreadsheet file. A second model from another provider read this part and closed its review on 25 November.
- A test that guards the connections of the program. During the tests the program may connect only to the same computer, and the gateway only to the providers named in its policy. Any other connection, and any reading of files outside the program's own folders, fails the run. The sentence about no telemetry in the description of the program points to this test and says no more than the test shows. The review of this part was closed on 26 November for both systems.
- A supported change of the gateway's spending limit that keeps what was already spent. The review found no way for money to be renewed or for spending to be lost.

What is still under review:

- Recognition of names of people, companies and addresses on the device, before anything is sent. Eight readings in a row each found a new shape of the same weakness, so the weakness is now searched by a generated test of tens of thousands of cases with fixed rules for what may never go out.
- A marker in the preview before sending. The person sees what the program replaced and what would go out in plain text, selects more to hide, and the hidden text is replaced before sending, not covered. Where the program is unsure it shows the place and refuses to send until the person hides it or changes the text.
- Reading of attached spreadsheet, text and PDF files on the device, in a separate process without keys. The file itself is never sent. Content that is hidden in the file is marked, and a number format the program cannot reproduce exactly is shown as unread instead of being guessed.

Limits: all of this is tested on fictitious data only. The marker hides what the person selects, not what the rest of the text reveals by context. Scans and photographs are not read yet.

## PL

### Paczka próbna Suverii dostaje rozpoznawanie nazw, mazak i strażnika sieci przed pierwszym testerem spoza fundacji

25 i 26 listopada 2026 paczka próbna prototypu Suverii dla Windows została rozbudowana, zanim trafi do pierwszego testera spoza fundacji. Fundator zdecydował 26 listopada, że tester zacznie dopiero wtedy, gdy paczka będzie użyteczna w codziennej pracy z dokumentami, nawet jeśli potrwa to kilka dni dłużej. Nikt spoza fundacji jeszcze z paczki nie korzystał.

Co działa w testach na Linuksie i na Windows, na danych fikcyjnych:

- Licznik zużycia i kosztu na stronie, kafelki z zapisanymi instrukcjami i zapis tabel do pliku arkusza. Drugi model od innego dostawcy przeczytał tę część i zamknął jej przegląd 25 listopada.
- Test, który pilnuje połączeń programu. W testach program może łączyć się tylko z tym samym komputerem, a brama tylko z dostawcami wpisanymi w jej politykę. Każde inne połączenie i każdy odczyt plików spoza własnych folderów programu oblewa przebieg. Zdanie o braku telemetrii w opisie programu wskazuje na ten test i nie mówi więcej, niż test pokazuje. Przegląd tej części zamknięto 26 listopada dla obu systemów.
- Obsługiwana zmiana limitu wydatków bramy, która zachowuje to, co już wydano. Przegląd nie znalazł drogi, którą pieniądze by się odnawiały albo wydatek znikał.

Co jest jeszcze w przeglądzie:

- Rozpoznawanie imion i nazwisk, firm i adresów na urządzeniu, zanim cokolwiek zostanie wysłane. Osiem czytań z rzędu znajdowało za każdym razem nowy kształt tej samej słabości, więc szuka jej teraz test generowany z dziesiątkami tysięcy przypadków i stałymi regułami tego, co nigdy nie może wyjść.
- Mazak w podglądzie przed wysłaniem. Osoba widzi, co program zastąpił, a co wyszłoby jawnie, zaznacza, co jeszcze ukryć, a ukryty tekst jest przed wysłaniem zastępowany, nie zakrywany. Tam, gdzie program nie jest pewny, pokazuje to miejsce i odmawia wysłania, dopóki osoba go nie ukryje albo nie zmieni tekstu.
- Odczyt załączonych plików arkusza, tekstu i PDF na urządzeniu, w osobnym procesie bez kluczy. Sam plik nigdy nie jest wysyłany. Treść ukryta w pliku jest oznaczana, a format liczby, którego program nie umie odtworzyć dokładnie, jest pokazywany jako nieodczytany, a nie zgadywany.

Granice: wszystko to jest sprawdzone tylko na danych fikcyjnych. Mazak ukrywa to, co osoba zaznaczy, a nie to, co reszta tekstu zdradza z kontekstu. Skanów i zdjęć program jeszcze nie czyta.
