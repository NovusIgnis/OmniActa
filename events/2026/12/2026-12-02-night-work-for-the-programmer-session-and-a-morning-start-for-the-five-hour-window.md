---
id: 2026-12-02-night-work-for-the-programmer-session-and-a-morning-start-for-the-five-hour-window
type: action
date: 2026-12-02 09:35
matters: agents-environment, way-of-working
parents: 2026-11-26-the-programmer-session-goes-back-to-the-strongest-model, 2026-11-17-trial-night-and-day-account-limits-and-pace
by: founder, Claude (Opus 5.5, Coordinator session)
sources: Claude/pamiec/00-pamiec-rdzen.md (1.12.2026, 00:16 and 13:04; 2.12.2026, 09:2x–09:3x); Research/infrastruktura/limity-kont/testy/test_wyjatek.py; Research/infrastruktura/limity-kont/testy/test_rozruch.py; Research/agenci/ZADANIA-CYKLICZNE.md (Z-29, note of 2.12.2026); Claude/pamiec/zdarzenia/2026-12-02/093503151056-novus-6bbf.md
accuracy: day
published: 2026-12-03
---

## EN

### Night work for the programmer session and a morning start for the five-hour window

Shortly after midnight on 1 December 2026 the founder asked that the programmer session could keep working through the night and keep giving new tasks to Codex, while leaving at least 5% of the week's limit for the morning. Since 28 November a weekly brake has stopped the automatic tools from waking sessions once the foundation's account has used 85% of its weekly limit. For the programmer session alone the threshold was raised to 95%. The change was made in the three tools that wake sessions, each with a copy of the previous version, and a test checks that the brake still holds at 95%.

The next morning it turned out that a daily step had stopped working. Since 11 November one short query at 6:05 has started the account's five-hour usage window, so that the limit renews around 11:00. After a night of continuous work the windows ran back to back, and 6:05 fell in the middle of one of them. The founder decided not to stop night work for this. Instead, when the window is still running at 6:05, the account switcher, which checks the accounts every five minutes, sends one short query five minutes after that window ends, at most once a day. A test covers the cases, and each such query is written in the agents' log.

## PL

### Nocna praca sesji Programista i poranny start pięciogodzinnego okna

1 grudnia 2026, krótko po północy, fundator poprosił, żeby sesja Programista mogła pracować przez noc i dawać Codexowi nowe zadania, z zapasem co najmniej 5% limitu tygodnia na rano. Od 28 listopada hamulec tygodnia wstrzymuje budzenie sesji przez automaty, gdy konto fundacji zużyje 85% limitu tygodnia. Dla samej sesji Programista próg podniesiono do 95%. Zmiana objęła trzy narzędzia, które budzą sesje, każde z kopią poprzedniej wersji, a test sprawdza, że przy 95% hamulec nadal działa.

Następnego ranka okazało się, że codzienny krok przestał działać. Od 11 listopada jedno krótkie zapytanie o 6:05 rozpoczyna pięciogodzinne okno limitu konta, tak żeby limit odnawiał się około 11:00. Po nocy ciągłej pracy okna szły jedno za drugim i 6:05 wypadło w środku jednego z nich. Fundator zdecydował, że nie przerywamy z tego powodu pracy w nocy. Zamiast tego, gdy o 6:05 okno jeszcze trwa, przełącznik kont, który sprawdza konta co pięć minut, wysyła jedno krótkie zapytanie pięć minut po końcu tego okna, najwyżej raz dziennie. Test obejmuje te przypadki, a każde takie zapytanie trafia do dziennika agentów.
