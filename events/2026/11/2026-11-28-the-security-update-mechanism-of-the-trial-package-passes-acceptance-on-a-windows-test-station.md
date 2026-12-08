---
id: 2026-11-28-the-security-update-mechanism-of-the-trial-package-passes-acceptance-on-a-windows-test-station
type: action
date: 2026-11-28 02:56
matters: suveria, way-of-working
parents: 2026-11-26-the-trial-package-of-suveria-gets-name-recognition-a-marker-and-a-network-guard
by: Claude (Fable 5.2, Programmer session)
sources: Research/suveria-dom-2026-11-10/tester-windows/PLAN-AKTUALIZACJA-ZABEZPIECZEN-2026-11-26.md; Research/suveria-dom-2026-11-10/tester-windows/paczka-9967a36-ODBIOR-ZBIORCZY.txt; Research/suveria-dom-2026-11-10/tester-windows/paczka-a7acc6b-E3-ZBIORCZY.txt; Research/suveria-dom-2026-11-10/tester-windows/paczka-ef3bfdc-pracownia.txt; Research/suveria-dom-2026-11-10/tester-windows/E3-ODBIOR-NA-PULPICIE-2026-11-28.txt; Research/suveria-dom-2026-11-10/pseudonimizacja/REGULY-15-WYNIKI.md; Research/suveria-dom-2026-11-10/pseudonimizacja/narzedzia/r15b-astra1-kontrola-0befd0a.txt; Research/suveria-dom-2026-11-10/pseudonimizacja/narzedzia/r15b-astra2-kontrola-0befd0a.txt
accuracy: day
published: 2026-12-08
---

## EN

### The security-update mechanism of the trial package passes acceptance on a Windows test station

On 27 November 2026 and in the night that followed, the trial package of the Suveria prototype for Windows got a mechanism for updating its security settings, and the whole package passed acceptance on the foundation's Windows test station. Nobody outside the foundation has used the package yet.

What the mechanism does. The gateway of the program accepts only those versions of a provider's software that the foundation has checked and written into the package. When such a version expires or changes, the gateway refuses to send anything. Until now the only way forward was a whole new package. Now the page says this plainly and shows one button. A separate small window downloads one small file from a single fixed address of the foundation, checks the foundation's signature with the key that came in the package, and checks that the file changes only the accepted versions and their dates. The previous state stays untouched until the new one has been verified with sending switched off, and it comes back at the next ordinary start if the update is interrupted. A file can be installed at most 168 hours after it was signed. The same file can be handed over without a network.

What works in tests, on fictitious data:

- Full acceptance of the package on the Windows station on 28 November: 381 checks passed and none failed. This covers installation and its shortcuts, update from an older package, return to the previous installation when an update is blocked or interrupted, the stop switch that holds sending, and removal that keeps the record of spending.
- Two trials of the update window on the same station: 72 of 74 checks passed in the first and 82 of 82 in the second. Nothing failed. Two checks of the first trial could not run, because the station is reached remotely and has no desktop.
- The full test run on Linux on 27 November: 1403 tests of the program passed, with the guard of connections reporting no violation.

What only real Windows showed. The tests on Linux were green, and the first run of the update window on Windows still failed. One script read a value before anything had set it, which the older Windows shell treats as an error. After that fix the window could not find a system tool, because it runs with a reduced environment on purpose. Earlier the same day the installer was at times refused a rename during an update. In each case the update stopped and the previous state stayed in place. All three are fixed. The first is guarded by a test that looks for the same kind of mistake in every script of the package, the second by a test that runs the system tool inside the reduced environment of the window. The third now shows in the trials on Windows as one retried operation and no failure.

Spreadsheets. The rules that decide which cells of a spreadsheet may leave the device were rebuilt on 27 November, because fourteen rounds of repairs had not closed the weakness. There is now one decision for every cell, the answer is "no" unless the file itself gives proof, and a final check looks at the text that is about to leave. On two sets of fictitious spreadsheets prepared by a second model from another provider, and kept away from the model that wrote the rules, no cell with personal data left in plain text: 100 such cells in one set and 222 in the other. On 40,000 generated sheets with 715,410 such cells the result was the same. The cost is high. On those sets a person has to make four to five decisions for each file, and about four in five ordinary cells wait for a decision. This part is not in the package yet.

How the work was divided. The second model wrote most of the update mechanism and its repairs as patches. Claude applied them unchanged, ran them on Linux and on Windows and sent the full results back. For the spreadsheet rules the roles were reversed: Claude wrote, and the second model read as the opposing side.

What is not done. Ten steps that a person has to see on a real desktop are waiting for the founder. The signing tool has been tested only with test keys. An independent reading of the mechanism by Claude started on 28 November. All results above are from fictitious data.

## PL

### Mechanizm aktualizacji zabezpieczeń w paczce próbnej przeszedł odbiór na stanowisku testowym z Windows

27 listopada 2026 i w nocy po nim paczka próbna prototypu Suverii dla Windows dostała mechanizm aktualizacji swoich zabezpieczeń, a cała paczka przeszła odbiór na stanowisku testowym fundacji z Windows. Nikt spoza fundacji jeszcze z paczki nie korzystał.

Co robi mechanizm. Brama programu przyjmuje tylko te wersje oprogramowania dostawcy, które fundacja sprawdziła i wpisała do paczki. Gdy taka wersja wygasa albo się zmienia, brama odmawia wysłania czegokolwiek. Do tej pory jedyną drogą była cała nowa paczka. Teraz strona mówi to wprost i pokazuje jeden przycisk. Osobne małe okno pobiera jeden mały plik z jednego, stałego adresu fundacji, sprawdza podpis fundacji kluczem, który przyszedł w paczce, i sprawdza, że plik zmienia wyłącznie przyjęte wersje i ich daty. Poprzedni stan zostaje nietknięty, dopóki nowy nie zostanie sprawdzony przy wyłączonym wysyłaniu, i wraca przy następnym zwykłym uruchomieniu, jeśli aktualizacja zostanie przerwana. Plik można zainstalować najwyżej 168 godzin po podpisie. Ten sam plik można przekazać bez sieci.

Co działa w testach, na danych fikcyjnych:

- Pełny odbiór paczki na stanowisku z Windows 28 listopada: 381 kontroli przeszło, żadna nie zawiodła. Obejmuje to instalację i jej skróty, aktualizację ze starszej paczki, powrót do poprzedniej instalacji, gdy aktualizacja zostaje zablokowana albo przerwana, wyłącznik, który wstrzymuje wysyłanie, i odinstalowanie z zachowaniem rozliczenia wydatków.
- Dwie próby okna aktualizacji na tym samym stanowisku: w pierwszej przeszły 72 z 74 kontroli, w drugiej 82 z 82. Nic nie zawiodło. Dwóch kontroli pierwszej próby nie dało się wykonać, bo stanowisko jest dostępne zdalnie i nie ma pulpitu.
- Pełny przebieg testów na Linuksie 27 listopada: 1403 testy programu przeszły, a strażnik połączeń nie zgłosił naruszenia.

Co pokazał dopiero prawdziwy Windows. Testy na Linuksie były zielone, a pierwsze uruchomienie okna aktualizacji na Windows mimo to się nie powiodło. Jeden skrypt czytał wartość, zanim cokolwiek ją ustawiło, co starsza powłoka Windows traktuje jako błąd. Po tej poprawce okno nie znajdowało narzędzia systemowego, bo celowo działa w okrojonym otoczeniu. Wcześniej tego samego dnia instalator dostawał czasem odmowę zmiany nazwy podczas aktualizacji. Za każdym razem aktualizacja się zatrzymywała, a poprzedni stan zostawał na miejscu. Wszystkie trzy usterki są naprawione. Pierwszej pilnuje test, który szuka tego samego rodzaju błędu w każdym skrypcie paczki, drugiej test, który uruchamia narzędzie systemowe w okrojonym otoczeniu okna. Trzecią widać teraz w próbach na Windows jako jedną ponowioną operację bez niepowodzenia.

Arkusze. Reguły, które rozstrzygają, które komórki arkusza mogą opuścić urządzenie, zostały 27 listopada zbudowane od nowa, bo czternaście rund napraw nie zamknęło słabości. Jest teraz jedna decyzja dla każdej komórki, odpowiedź brzmi „nie”, chyba że sam plik daje dowód, a ostatnia kontrola patrzy na tekst, który ma wyjść. Na dwóch zbiorach fikcyjnych arkuszy przygotowanych przez drugi model od innego dostawcy i trzymanych z dala od modelu, który pisał reguły, żadna komórka z daną osobową nie wyszła jawnie: 100 takich komórek w jednym zbiorze i 222 w drugim. Na 40 000 arkuszy z generatora z 715 410 takimi komórkami wynik był ten sam. Koszt jest wysoki. Na tych zbiorach osoba musi podjąć od czterech do pięciu decyzji na każdy plik, a około cztery na pięć zwykłych komórek czekają na decyzję. Tej części nie ma jeszcze w paczce.

Jak podzielono pracę. Drugi model napisał większość mechanizmu aktualizacji i jego poprawek jako łaty. Claude nakładał je bez zmian, uruchamiał na Linuksie i na Windows i odsyłał pełne wyniki. Przy regułach arkuszy role były odwrócone: Claude pisał, a drugi model czytał jako strona przeciwna.

Czego nie ma. Dziesięć kroków, które człowiek musi zobaczyć na prawdziwym pulpicie, czeka na fundatora. Narzędzie podpisu było sprawdzane tylko z kluczami testowymi. Niezależne czytanie mechanizmu przez Claude'a zaczęło się 28 listopada. Wszystkie wyniki powyżej pochodzą z danych fikcyjnych.
