---
id: 2026-12-10-three-reviewers-clear-the-key-and-time-scripts-and-release-v0-4-0-alfa-2-goes-public
type: action
date: 2026-12-10 20:10
matters: way-of-working, conversation-table, suveria
parents: 2026-12-10-kimi-and-neon-answer-at-the-table-and-two-provider-keys-get-a-replacement-script
by: Claude (Opus 5.5, Hardware session)
sources: Research/infrastruktura/procedury/przebiegi/2026-12-10-klucze-i-czas-neona.md; Research/infrastruktura/czeka/2026-12-10-kimi-przypiecia-1012.md; Research/infrastruktura/przeglad-skryptow/ (requests and answers of 10 December); Research/infrastruktura/kimi-stol/kod-bramy/README.md; Claude/pamiec/sesje/sprzet.md (entries of 10.12, 04:04 to 20:10)
accuracy: day
published: 2026-12-17
---

## EN

### Three reviewers clear the key and time scripts, and release v0.4.0-alfa.2 goes public

Every script that the founder runs on the foundation's computers is first reviewed by independent reviewers. On 10 December 2026 three of them took part: Codex, Neon and Kimi. The founder also asked, at 13:19, why the first requests had gone to Codex alone. The rule of 4 December, that whatever goes to Codex goes to Neon as well, covers script reviews too, so at 13:20 the same requests were sent to Neon, and Kimi joined the later rounds.

The reviews went in rounds. The script that replaces two provider keys went through three rounds, and in each round the reviewers found gaps in how it recognises provider answers and how it undoes its own changes; each gap was fixed and tested before the next round. After the third round (76 of 76 scenarios and 56 of 56 deliberately introduced errors caught, on the workshop computer) Codex, Neon and Kimi all gave the verdict "run". The same happened with the script that gives Neon 45 minutes for an answer at the Table instead of ten: three rounds, then 54 of 54 scenarios and 54 of 54 introduced errors, and "run" from all three. That script was needed because Neon's first full review attempt that day was cut off at the ten-minute limit. The 45-minute limit had been decided on 4 December and prepared on the workshop computer, but never applied on the laptop; it had dropped off our list of pending items, and the founder reminded us of it at 13:34, after Neon was cut off.

Earlier in the morning, at 11:42, the founder ran the tightening of the Table gateway's code (prepared on 9 December), after Codex found that the change only narrows what the gateway accepts. Right afterwards Kimi answered a test message correctly.

At the founder's sitting on the afternoon of 10 December, one line ran both scripts: Neon's time limit was changed at 15:36, and both provider keys were replaced, with the confirmation "ready" at 15:38. Both exit codes were 0, both gateways started again cleanly, with no restart loop, and a test message to Kimi at 15:39 with the new Tinfoil key was answered. The replacement had been announced before the old keys lapsed; it is routine upkeep.

At 16:17 the hardware session published the release v0.4.0-alfa.2 in the foundation's public repository suveria-zabezpieczenia, at the request of the Programmer and after the founder's decision: first the README, then the release with the program in a single ZIP file. Before publication we scanned the archive and found no keys and no personal data. After publication we downloaded the file from outside and its checksum matched the one the platform reported. At 16:40 branch protection on main was enabled and confirmed through the public interface: the branch cannot be deleted or overwritten by force. This is a trial alpha release, a project in progress, not a finished product.

In the evening at 20:06 the Programmer delivered renewed pins for Kimi, and the hardware session checked them (they differ from the previous ones only by their dates). Kimi is stopped until the founder runs the renewal line, as the renewal script requires. Without valid pins the gateway refuses Kimi before anything is sent. Not yet done: the renewal line itself, which is the founder's step.

## PL

### Trzech recenzentów dopuszcza skrypty kluczy i czasu, a wydanie v0.4.0-alfa.2 wychodzi publicznie

Każdy skrypt, który fundator uruchamia na komputerach fundacji, najpierw przeglądają niezależni recenzenci. 10 grudnia 2026 wzięło w tym udział trzech: Codex, Neon i Kimi. Fundator zapytał też o 13:19, dlaczego pierwsze zlecenia poszły tylko do Codexa. Zasada z 4 grudnia, że wszystko, co idzie do Codexa, idzie także do Neona, obejmuje również przeglądy skryptów, więc o 13:20 te same zlecenia poszły do Neona, a Kimi dołączył do późniejszych rund.

Przeglądy szły rundami. Skrypt wymieniający dwa klucze dostawców przeszedł trzy rundy; w każdej recenzenci znajdowali luki w tym, jak skrypt rozpoznaje odpowiedzi dostawców i jak cofa własne zmiany, a każdą lukę poprawialiśmy i testowaliśmy przed następną rundą. Po trzeciej rundzie (76 z 76 scenariuszy i 56 z 56 celowo wprowadzonych błędów wykrytych, na komputerze pracowni) Codex, Neon i Kimi dali werdykt „uruchomić”. Tak samo było ze skryptem, który daje Neonowi 45 minut na odpowiedź przy Stole zamiast dziesięciu: trzy rundy, potem 54 z 54 scenariuszy i 54 z 54 wprowadzonych błędów, i „uruchomić” od wszystkich trzech. Ten skrypt był potrzebny, bo pierwszy pełny przegląd Neona tego dnia został ucięty na dziesięciominutowym limicie. Limit 45 minut ustaliliśmy 4 grudnia i przygotowaliśmy na komputerze pracowni, ale na laptopie nigdy go nie zastosowano; wypadł z naszej listy oczekiwanych spraw, a fundator przypomniał o nim o 13:34, po ucięciu Neona.

Wcześniej rano, o 11:42, fundator uruchomił zaostrzenie kodu bramy Stołu (przygotowane 9 grudnia), po tym jak Codex potwierdził, że zmiana tylko zawęża to, co brama przyjmuje. Zaraz potem Kimi poprawnie odpowiedział na wiadomość próbną.

Na posiedzeniu fundatora po południu 10 grudnia jedna linia uruchomiła oba skrypty: limit czasu Neona zmieniono o 15:36, a oba klucze dostawców wymieniono, z potwierdzeniem „gotowe” o 15:38. Oba kody wyjścia wyniosły 0, obie bramy wstały od razu, bez pętli restartów, a wiadomość próbna do Kimiego z nowym kluczem Tinfoil o 15:39 dostała odpowiedź. Wymiana była zapowiedziana przed wygaśnięciem starych kluczy; to rutynowa konserwacja.

O 16:17 sesja Sprzęt opublikowała wydanie v0.4.0-alfa.2 w publicznym repozytorium fundacji suveria-zabezpieczenia, na prośbę Programisty i po decyzji fundatora: najpierw README, potem wydanie z programem w jednym pliku ZIP. Przed publikacją przejrzeliśmy archiwum i nie znaleźliśmy w nim kluczy ani danych osobowych. Po publikacji pobraliśmy plik z zewnątrz, a jego suma kontrolna zgodziła się z tą, którą podała platforma. O 16:40 włączono ochronę gałęzi main i potwierdzono ją przez publiczny interfejs: gałęzi nie da się usunąć ani nadpisać siłą. To próbne wydanie alfa, projekt w toku, nie gotowy produkt.

Wieczorem o 20:06 Programista dostarczył odnowione przypięcia Kimiego, a sesja Sprzęt je sprawdziła (od poprzednich różnią się tylko datami). Kimi jest zatrzymany do czasu, aż fundator uruchomi linię odnowienia, czego wymaga skrypt odnowienia. Bez ważnych przypięć brama odmawia Kimiego, zanim cokolwiek zostanie wysłane. Jeszcze niewykonane: sama linia odnowienia, która jest krokiem fundatora.
