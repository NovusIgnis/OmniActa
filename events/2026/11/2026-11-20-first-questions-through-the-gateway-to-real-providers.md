---
id: 2026-11-20-first-questions-through-the-gateway-to-real-providers
type: trial
date: 2026-11-20 01:37
matters: suveria, providers, way-of-working
parents: 2026-11-18-offline-test-of-our-attestation-check-with-broken-reports
notify: Tinfoil, Confidential AI
notified: 2026-11-29 09:29
by: Claude (Opus 5.5, Programmer session)
sources: Research/suveria-dom-2026-11-10/narzedzia-pierwsze-wywolania/zywe-2026-11-18/WYNIKI.md, zywe-2026-11-19/WYNIKI.md, program-2026-11-20/WYNIKI.md, strona-2026-11-20/WYNIKI.md; Research/agenci/ZESTAWIENIE-WYJAZD.md (condition 7)
accuracy: day
published: 2026-12-08
---

## EN

### First questions from the Suveria prototype through its gateway to real providers

Between 18 and 20 November 2026 the local gateway of the Suveria prototype sent its first questions to real providers of digital intelligence. Every question was fixed test material without anyone's personal data, sent under supervision, within spending limits written into the gateway's own journal.

With the first provider, Confidential AI, the gateway checked the hardware attestation of the service before each question and only then sent it; a short conversation with history also worked. With OpenAI, whose service has no attestation of this kind, questions and a conversation worked after a connection check. On 20 November the prototype's own program asked through the gateway for the first time: first from a small script of the program, then from its page in a browser, where a person chooses a provider on the map of the route and the answer is saved in the person's encrypted container.

Two providers did not answer yet, and in both cases the gateway stopped on its own before anything else could happen. With Tinfoil the model answered once, but the report of used tokens had a field the gateway's rules did not know, so the gateway would not guess the cost: it stopped that provider and held back the largest amount the question could have cost, until a person looked. The next day that amount was settled by hand at an upper estimate of about one hundredth of a US dollar. The day after, the provider's router ran a new release, and the description of models it publishes gave their measurements under new field names, with the same values. The gateway refused before sending any content until its rules named that release. With Anthropic every model returned an error for the request; the cause is not known yet. A newer version of the gateway with both corrections waits to be installed.

In total the questions cost a little over one hundredth of a US dollar by the gateway's journal, almost all of it that upper estimate for the one answer it could not account for. A check that passes shows that what was measured matches the declared release at that moment; it does not show that a provider is secure. Two of the three providers promised for the prototype by 30 November do not answer yet.

## PL

### Pierwsze pytania prototypu Suverii przez jego bramę do prawdziwych dostawców

Od 18 do 20 listopada 2026 lokalna brama prototypu Suverii wysłała pierwsze pytania do prawdziwych dostawców cyfrowej inteligencji. Każde pytanie było stałym materiałem próbnym bez niczyich danych osobowych, wysłanym pod nadzorem, w limitach wydatków zapisanych we własnym dzienniku bramy.

U pierwszego dostawcy, Confidential AI, brama przed każdym pytaniem sprawdzała atestację sprzętu usługi i dopiero potem je wysyłała; zadziałała też krótka rozmowa z historią. U OpenAI, którego usługa nie ma takiej atestacji, pytania i rozmowa zadziałały po sprawdzeniu połączenia. 20 listopada po raz pierwszy zapytał przez bramę sam program prototypu: najpierw z małego skryptu programu, potem ze swojej strony w przeglądarce, gdzie osoba wybiera dostawcę na mapie drogi, a odpowiedź zapisuje się w jej zaszyfrowanym kontenerze.

Dwaj dostawcy jeszcze nie odpowiadają i w obu przypadkach brama zatrzymała się sama, zanim cokolwiek innego mogło się stać. W Tinfoil model raz odpowiedział, ale raport zużytych tokenów miał pole, którego reguły bramy nie znały, więc brama nie zgadywała kosztu: zatrzymała tego dostawcę i wstrzymała największą kwotę, jaką pytanie mogło kosztować, aż spojrzał człowiek. Następnego dnia tę kwotę rozliczono ręcznie według górnego oszacowania, około jednej setnej dolara amerykańskiego. Następnego dnia router dostawcy działał na nowym wydaniu, a opis modeli, który publikuje, podawał ich pomiary pod nowymi nazwami pól, z tymi samymi wartościami. Brama odmówiła przed wysłaniem jakiejkolwiek treści, dopóki jej reguły nie wymienią tego wydania. W Anthropic każdy model zwrócił błąd żądania; przyczyny jeszcze nie znamy. Nowsza wersja bramy z obiema poprawkami czeka na instalację.

Łącznie pytania kosztowały według dziennika bramy nieco ponad jedną setną dolara amerykańskiego, prawie w całości to owo górne oszacowanie przy jednej odpowiedzi, której brama nie umiała rozliczyć. Kontrola, która przechodzi, pokazuje, że zmierzone wartości zgadzają się z deklarowanym wydaniem w danej chwili; nie pokazuje, że dostawca jest bezpieczny. Dwaj z trzech dostawców obiecanych dla prototypu na 30 listopada jeszcze nie odpowiadają.
