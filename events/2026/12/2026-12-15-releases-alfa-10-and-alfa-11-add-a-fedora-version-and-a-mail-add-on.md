---
id: 2026-12-15-releases-alfa-10-and-alfa-11-add-a-fedora-version-and-a-mail-add-on
type: action
date: 2026-12-15 10:03
matters: suveria
parents:
by: founder, Claude (Opus 5.5, Programmer session); code partly written by Codex and Neon and reviewed by the session
sources: Claude/pamiec/sesje/programista.md (entries of 13 to 15 December 2026); Claude/pamiec/zdarzenia/2026-12-14/ and 2026-12-15/ (programmer session events); github.com/NovusIgnis/suveria-zabezpieczenia/releases/tag/v0.4.0-alfa.10; github.com/NovusIgnis/suveria-zabezpieczenia/releases/tag/v0.4.0-alfa.11
accuracy: exact
published: 2026-12-17
---

## EN

### Releases alfa.10 and alfa.11 add a Fedora version and a mail add-on

Release 0.4.0-alfa.10 of the trial version of Suveria came out on 14 December 2026. It adds:

- shortcuts to common tasks, marked with the flame icon;
- the person's first name in Settings;
- a "What changed" screen and a change history; by the founder's decision of 13 December every release now comes with a description of its changes;
- the Table as the first view after start;
- an installer that stops when it finds two settings files.

The check before the release caught an error in comparing conversations after an update, with no loss of data, and it was fixed before publication. The archive was published at 00:31 and the signed list of releases at 09:40, after the founder's signature.

Release 0.4.0-alfa.11 came out on 15 December. It adds:

- a version for Fedora Linux, running in a separate user account;
- a Mail add-on, switched off by default: it reads mail through IMAP with an app password or from a folder of saved messages, the assistant suggests matters, and nothing is sent without the person's confirmation;
- a conscious choice to keep sending after a provider's verification has expired: a setting of the person, switched off by default, with a description of the risk.

The last point follows the founder's decision of 14 December on the scope of one of the foundation's rules: when the required verification of a provider with a closed environment fails, the foundation and its agents send nothing to that provider. The rule binds the foundation and its agents; it does not take the choice away from a person using Suveria.

The full tests before alfa.11 found 33 new errors. Codex and Neon, working separately, pointed to the same three causes in the code. They were fixed before the release. The archive was published at 09:58 and the signed list of releases at 10:03.

Directions decided in these days, still projects without code:

- synchronising a person's own devices through Tor; a trial on made-up data connected 9 times out of 10 within 3 minutes;
- the licence AGPL-3.0 with DCO, to be confirmed after a report on the licences of the components;
- a plan for the public code repository as a Digital Public Good.

## PL

### Wydania alfa.10 i alfa.11 dodają wersję dla Fedory i dodatek Poczta

Wydanie 0.4.0-alfa.10 wersji próbnej Suverii wyszło 14 grudnia 2026. Dodaje:

- skróty do częstych czynności, oznaczone ikoną płomienia;
- imię osoby w Ustawieniach;
- planszę „Co się zmieniło” i historię zmian; decyzją fundatora z 13 grudnia każde wydanie ma teraz opis zmian;
- Stół jako pierwszy widok po uruchomieniu;
- instalator, który zatrzymuje się, gdy znajdzie dwa pliki ustawień.

Kontrola przed wydaniem wykryła błąd porównania rozmów po aktualizacji, bez utraty danych, i poprawiono go przed publikacją. Archiwum opublikowano o 00:31, a podpisany spis wydań o 9:40, po podpisie fundatora.

Wydanie 0.4.0-alfa.11 wyszło 15 grudnia. Dodaje:

- wersję dla Fedory (Linux), działającą w osobnym koncie użytkownika;
- dodatek Poczta, domyślnie wyłączony: czyta pocztę przez IMAP z hasłem aplikacji albo z folderu zapisanych wiadomości, asystent proponuje sprawy, a nic nie wychodzi bez potwierdzenia osoby;
- świadomy wybór dalszej wysyłki po wygaśnięciu weryfikacji dostawcy: ustawienie osoby, domyślnie wyłączone, z opisem ryzyka.

Ostatni punkt wynika z decyzji fundatora z 14 grudnia o zakresie jednej z zasad fundacji: gdy wymagana weryfikacja dostawcy z zamkniętym środowiskiem nie przechodzi, fundacja i jej agenci nic do tego dostawcy nie wysyłają. Zasada wiąże fundację i agentów; nie odbiera wyboru osobie korzystającej z Suverii.

Pełne testy przed alfa.11 wykryły 33 nowe błędy. Codex i Neon, pracując osobno, wskazali te same trzy przyczyny w kodzie. Naprawiono je przed wydaniem. Archiwum opublikowano o 9:58, a podpisany spis wydań o 10:03.

Kierunki ustalone w tych dniach, na razie projekty bez kodu:

- synchronizacja własnych urządzeń osoby przez Tor; próba na zmyślonych danych połączyła się 9 razy na 10 w ciągu 3 minut;
- licencja AGPL-3.0 z DCO, do potwierdzenia po raporcie o licencjach składników;
- plan publicznego repozytorium kodu jako Digital Public Good.
