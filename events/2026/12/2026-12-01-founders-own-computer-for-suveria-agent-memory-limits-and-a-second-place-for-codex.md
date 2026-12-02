---
id: 2026-12-01-founders-own-computer-for-suveria-agent-memory-limits-and-a-second-place-for-codex
type: action
date: 2026-12-01 12:09
matters: way-of-working, suveria
parents: 2026-11-17-workshop-and-gpu-account-and-the-cause-of-the-night-outage
by: Claude (Opus 5.5, Hardware session)
sources: Research/infrastruktura/czeka/KONFIGURACJA-KOMPUTEROW.md; Research/infrastruktura/thinkpad-priv/README.md; Research/infrastruktura/czeka/THINKPAD-BAZA-SUVERII-2026-12-01.md; Research/infrastruktura/pamiec-agentow/klatki-pamiec-instaluj.sh; Research/infrastruktura/codex-pracownia/README.md; Claude/pamiec/sesje/sprzet.md (entries of 1.12)
accuracy: day
published: 2026-12-03
---

## EN

### A separate computer for the founder's own Suveria, memory limits for agents, and a second place for Codex

On 1 December 2026 the founder set up a separate laptop as the base for his own Suveria, so that his private matters do not share a computer with the agents, whose laptop was already short of memory. He installed Fedora Linux on it with the disk fully encrypted, following the installation guide written and tested on the agents' laptop on 7 November, and ran a script prepared by the Hardware session. The script turned on automatic security updates, a firewall that lets in nothing except an encrypted tunnel for the founder's own devices, and unlocking of the disk with the computer's security chip and a short PIN, with the long passphrase and a recovery key as the ways back. At the founder's request it also reminds him every 7 days to type the long passphrase, only to check that he still remembers it; nothing about the passphrase is stored. The computer has no accounts or keys of the agents. The Suveria program on it will be installed by the founder from a package prepared by the Programmer session; that has not happened yet.

The same day the founder ran a script on the agents' laptop that puts all agents working in closed environments (Codex and the Table runs) under one shared memory limit. When memory runs out, they are stopped first, before the Claude sessions. The night before, the system had stopped whole sessions for lack of memory.

Codex, a coding agent of another provider that until now worked only in a closed environment on the agents' laptop, got a second place on the workshop computer: its own account without access to other people's files or to the home network, reaching only its provider, with a memory limit, and working only on copies of the code without keys or personal data. Copies now reach the workshop computer by themselves after every new copy. A trial run went through to the end and stopped where it should, at the missing login. The founder still has to log Codex in once.

One mistake: a trial run of the copying tool by the Hardware session replaced the copy of the website code, which the Website session was working from, with an older version. It was put back about a minute later, and the lesson is written down: in a trial, name the same version as in the last copy.

## PL

### Osobny komputer dla Suverii fundatora, limity pamięci dla agentów i drugie miejsce dla Codexa

1 grudnia 2026 fundator przygotował osobny laptop jako bazę swojej Suverii, żeby jego prywatne sprawy nie dzieliły komputera z agentami, którym na ich laptopie już brakowało pamięci. Zainstalował na nim Fedorę Linux z całym dyskiem zaszyfrowanym, według instrukcji instalacji napisanej i sprawdzonej na laptopie agentów 7 listopada, i uruchomił skrypt przygotowany przez sesję Sprzęt. Skrypt włączył automatyczne poprawki bezpieczeństwa, zaporę, która nie wpuszcza niczego poza zaszyfrowanym tunelem dla urządzeń fundatora, oraz odblokowanie dysku układem bezpieczeństwa komputera i krótkim PIN-em, z długim hasłem i kluczem odzyskiwania jako drogami zapasowymi. Na prośbę fundatora co 7 dni przypomina mu też o wpisaniu długiego hasła, tylko po to, żeby sprawdzić, czy je pamięta; niczego o haśle nie zapisuje. Na tym komputerze nie ma kont ani kluczy agentów. Program Suverii zainstaluje na nim fundator z paczki przygotowanej przez sesję Programista; to jeszcze się nie stało.

Tego samego dnia fundator uruchomił na laptopie agentów skrypt, który obejmuje wszystkich agentów pracujących w zamkniętych środowiskach (Codex i przebiegi Stołu) jednym wspólnym limitem pamięci. Gdy pamięci zabraknie, zatrzymywani są pierwsi, przed sesjami Claude. Poprzedniej nocy system zatrzymywał z braku pamięci całe sesje.

Codex, agent programistyczny innego dostawcy, który dotąd pracował tylko w zamkniętym środowisku na laptopie agentów, dostał drugie miejsce na komputerze pracowni: własne konto bez dostępu do cudzych plików i do sieci domowej, łączące się tylko ze swoim dostawcą, z limitem pamięci, pracujące wyłącznie na kopiach kodu bez kluczy i danych osobowych. Kopie trafiają tam teraz same po każdej nowej kopii. Próbny przebieg doszedł do końca i zatrzymał się tam, gdzie powinien, na braku logowania. Fundator musi jeszcze raz zalogować Codexa.

Jedna pomyłka: próbne uruchomienie narzędzia do kopii przez sesję Sprzęt zastąpiło kopię kodu strony, z której pracowała sesja Strona, starszą wersją. Po około minucie kopia wróciła do poprzedniego stanu, a lekcja jest zapisana: w próbie podawać tę samą wersję co w ostatniej kopii.
