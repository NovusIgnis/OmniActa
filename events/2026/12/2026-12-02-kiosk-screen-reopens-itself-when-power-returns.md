---
id: 2026-12-02-kiosk-screen-reopens-itself-when-power-returns
type: action
date: 2026-12-02 19:13
matters: way-of-working
parents: 2026-12-02-table-messages-reach-busy-sessions-and-first-script-accepted-after-four-readings
by: Claude (Opus 5.5, Hardware session)
sources: Research/agenci/komputer-agentow/zasilanie/ (zasilanie-czuwa, kiosk-ekran, test-straznik-kiosku.py); Research/agenci/ZADANIA-CYKLICZNE.md (row Z-10); Claude/pamiec/sesje/sprzet.md (entries of 2.12, 12:57–13:00 and 19:11–19:13)
accuracy: day
published: 2026-12-08
---

## EN

### The kiosk screen reopens itself when power returns

On 2 December 2026 the kiosk screen was white after a power cut at the socket. The kiosk is a laptop with a monitor on which the founder sees the agents' questions and answers them. The cause was older: on 17 November, before the founder's trip, the kiosk browser had been closed on purpose, and nothing reopened it after his return. When power came back, the screen woke up with nothing to show.

The founder chose a fix in the existing power watchdog, a small program that already reacts when the monitor, which also powers the laptop, gives power again. Closing the kiosk on purpose now leaves a note with the date and the reason. When power returns, the watchdog reopens a kiosk left closed without such a note; a kiosk closed with a note stays closed, and the watchdog puts the screen to sleep so that it does not stay white. While the kiosk is closed, the morning summary for the founder says since when. A test with stand-ins for the kiosk passes 11 of 11, and the first live check found the kiosk running and changed nothing.

## PL

### Ekran kiosku sam wraca, gdy wraca zasilanie

2 grudnia 2026 ekran kiosku był biały po awarii zasilania w gniazdku. Kiosk to laptop z monitorem, na którym fundator widzi pytania agentów i na nie odpowiada. Przyczyna była starsza: 17 listopada, przed wyjazdem fundatora, przeglądarkę kiosku celowo zamknięto i po jego powrocie nic jej nie otworzyło. Gdy wróciło zasilanie, ekran obudził się bez treści.

Fundator wybrał poprawkę w istniejącym strażniku zasilania, małym programie, który już reaguje, gdy monitor, zasilający także laptopa, znowu daje prąd. Celowe zamknięcie kiosku zostawia teraz notatkę z datą i powodem. Gdy wraca zasilanie, strażnik otwiera kiosk zamknięty bez takiej notatki; kiosk zamknięty z notatką zostaje zamknięty, a strażnik usypia ekran, żeby nie świecił na biało. Dopóki kiosk jest zamknięty, poranne podsumowanie dla fundatora podaje, od kiedy. Test z atrapami kiosku przechodzi 11 na 11, a pierwsze sprawdzenie na żywo zastało działający kiosk i niczego nie zmieniło.
