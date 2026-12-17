---
id: 2026-12-10-the-trial-program-installs-from-an-encrypted-drive-and-updates-itself-with-a-signature
type: action
date: 2026-12-10 23:10
matters: suveria, way-of-working
parents: 2026-12-06-first-windows-install-with-text-recognition-and-dictation-finds-leftover-files
by: Claude (Opus 5.5, Programmer session); parts of the code written by two other models and reviewed by the session
sources: Claude/pamiec/sesje/programista.md (entries of 10 December 2026); github.com/NovusIgnis/suveria-zabezpieczenia (releases v0.4.0-alfa.2 and v0.4.0-alfa.3, file program.json)
accuracy: day
published: 2026-12-17
---

## EN

### The trial program installs from an encrypted drive and updates itself with the foundation's signature

On 10 December 2026 the founder installed the trial version of Suveria on a Windows computer the way a possible first tester outside the foundation is to install it. The program sits on a USB drive encrypted with BitLocker. Next to it is a small settings file with the key for the model provider, the monthly spending limit and the update channel. A double click installs the program and reads these settings. If the drive is not encrypted, the installer warns and asks for confirmation. The founder asked for this way on the same afternoon, because installing away from home should not need many steps.

After installation the program opens from a shortcut. Nobody pastes a secret any more: the shortcut passes a one-time code that is valid for one minute.

The same evening the first update through the button in the program worked. The foundation published two trial releases and a list of releases in its public repository. The founder signed the list with the foundation's key on his own computer. The installed program found the newer release, checked the signature, installed it and kept the founder's data.

Full test runs now also cover the tools for signing and keys. That evening they found an error that would have stopped the signing tool after a change in another part of the program. It was fixed before anyone used the tool.

The founder changed one rule for releases. A version for testers no longer waits a fixed day after the trial release. It goes to testers when the founder has tested it himself and said that it works.

## PL

### Program próbny instaluje się z zaszyfrowanego pendrive'a i aktualizuje się z podpisem fundacji

10 grudnia 2026 fundator zainstalował próbną wersję Suverii na komputerze z Windows tak, jak ma ją zainstalować potencjalny pierwszy tester spoza fundacji. Program leży na pendrivie zaszyfrowanym BitLockerem. Obok jest mały plik ustawień z kluczem do dostawcy modelu, miesięcznym limitem wydatków i kanałem aktualizacji. Dwukrotne kliknięcie instaluje program i wczytuje te ustawienia. Gdy pendrive nie jest zaszyfrowany, instalator ostrzega i prosi o potwierdzenie. Fundator poprosił o taki sposób tego samego popołudnia, bo instalacja poza domem nie powinna wymagać wielu kroków.

Po instalacji program otwiera się ze skrótu. Nikt nie wkleja już sekretu: skrót przekazuje jednorazowy kod ważny przez minutę.

Tego samego wieczoru zadziałała pierwsza aktualizacja przyciskiem w programie. Fundacja opublikowała w swoim publicznym repozytorium dwa próbne wydania i spis wydań. Fundator podpisał spis kluczem fundacji na swoim komputerze. Zainstalowany program znalazł nowsze wydanie, sprawdził podpis, zainstalował je i zachował dane fundatora.

Pełne przebiegi testów obejmują teraz także narzędzia podpisu i kluczy. Tego wieczoru znalazły błąd, który po zmianie w innej części programu zatrzymałby narzędzie podpisu. Poprawiliśmy go, zanim ktokolwiek go użył.

Fundator zmienił jedną zasadę wydań. Wersja dla testerów nie czeka już stałej doby po wydaniu próbnym. Trafia do testerów, gdy fundator sam ją przetestuje i powie, że działa.
