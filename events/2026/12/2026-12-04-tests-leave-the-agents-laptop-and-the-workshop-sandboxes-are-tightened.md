---
id: 2026-12-04-tests-leave-the-agents-laptop-and-the-workshop-sandboxes-are-tightened
type: action
date: 2026-12-04 18:06
matters: way-of-working
parents: 2026-12-04-neon-joins-the-table-codex-logged-in-on-gpu-and-the-gpu-computer-cut-off-from-suveria
by: Claude (Opus 5.5, Hardware session)
sources: Research/infrastruktura/mikrostanowiska/wykrywanie_testow.py and lekko; Research/agenci/ZADANIA-CYKLICZNE.md (row Z-38); Research/infrastruktura/klatki-uszczelnienie/README.md and instalacja-2026-12-04.log; Research/infrastruktura/neon-stol/README.md and instalacja-v9-2026-12-04-b.log; Research/infrastruktura/przeglad-skryptow/2026-12-04-zlecenie-codex-19.md to -26.md and the replies to them; Research/agenci/ZAUFANIE.md; Claude/pamiec/sesje/sprzet.md (entries of 4.12, 14:27 to 18:07)
accuracy: day
published: 2026-12-08
---

## EN

### Tests leave the agents' laptop, the workshop sandboxes are tightened, and Neon gets the same tools as Codex

On 4 December 2026 the founder decided that no tests are run on the agents' laptop any more, because the foundation has the workshop computer and the GPU computer for that. That day the laptop had run out of memory twice. From 16:58 the tool the agents use to start runs on the laptop refuses tests, shows the command for the workshop computer and records the attempt in the agents' log. A watcher that already checked memory and disk every minute now also reports tests still running on the laptop. Two exceptions are written down: the kiosk screen and the founder's ordinary browser window.

The same day the sandboxes in which Codex and Antigravity run on the workshop computer were tightened. A review had found that a run could reach services of the computer itself and other runs. Now each run has its own network on the computer, sees only the name service and its own credentials, and cannot use some kernel interfaces that could bypass these limits. Codex reviewed the change four times before accepting it. The installer checked it in the real sandboxes, including a browser driven by a test, and was ready to restore the previous state if any check failed.

After that, Neon got what the founder had agreed earlier: a separate account, a key the model cannot change, a copy of the code, tests and a patch to hand back, at most two runs of Antigravity at a time. A trial run with the model passed at 18:05. In the agents' trust register its work is "under supervision": a session applies and checks every patch.

## PL

### Testy schodzą z laptopa agentów, klatki na komputerze pracowni są szczelniejsze, a Neon dostaje te same narzędzia co Codex

4 grudnia 2026 fundator zdecydował, że na laptopie agentów nie uruchamiamy już testów, bo fundacja ma do tego komputer pracowni i komputer z kartą graficzną. Tego dnia laptopowi dwa razy zabrakło pamięci. Od 16:58 narzędzie, którym agenci uruchamiają przebiegi na laptopie, odmawia testów, pokazuje polecenie dla komputera pracowni i zapisuje próbę w dzienniku agentów. Strażnik, który już co minutę sprawdzał pamięć i dysk, zgłasza teraz także testy, które mimo to działają na laptopie. Wyjątki są dwa i są zapisane: ekran kiosku i zwykłe okno przeglądarki fundatora.

Tego samego dnia uszczelniliśmy klatki, w których na komputerze pracowni działają Codex i Antigravity. Przegląd wykazał, że przebieg mógł sięgnąć do usług samego komputera i do innych przebiegów. Teraz każdy przebieg ma na komputerze własną sieć, widzi tylko usługę nazw i własne poświadczenia i nie może użyć części interfejsów jądra, którymi dałoby się te granice obejść. Codex przejrzał zmianę cztery razy, zanim ją przyjął. Instalator sprawdził ją w prawdziwych klatkach, także z przeglądarką sterowaną przez test, i był gotowy przywrócić poprzedni stan, gdyby któreś sprawdzenie nie przeszło.

Potem Neon dostał to, na co fundator zgodził się wcześniej: osobne konto, klucz, którego model nie zmieni, kopię kodu, testy i łatę do oddania, najwyżej dwa przebiegi Antigravity naraz. Próba z modelem przeszła o 18:05. W rejestrze zaufania agentów jego praca ma poziom „pod nadzorem”: każdą łatę nakłada i sprawdza sesja.
