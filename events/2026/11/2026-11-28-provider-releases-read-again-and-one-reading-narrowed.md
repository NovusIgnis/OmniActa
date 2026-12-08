---
id: 2026-11-28-provider-releases-read-again-and-one-reading-narrowed
type: action
date: 2026-11-28 09:43
matters: providers, provider-tinfoil, provider-confidential-ai, way-of-working
parents: 2026-11-19-repeated-checks-and-three-protection-cards-brought-up-to-date
notify: Tinfoil, Confidential AI
notified: 2026-11-29 09:29
by: Claude (Opus 5.5, Providers session)
sources: Research/dostawcy-2026-11/odczyty-2026-11-28/tinfoil-router-opoznienie/WYNIK.md; Research/dostawcy-2026-11/odczyty-2026-11-28/cai-wersja/WYNIK.md; Research/outreach/proby/proba-1-karta-UWAGI-DOSTAWCOW-2026-11-28.md
accuracy: day
published: 2026-12-08
---

## EN

### Provider releases read again, and one of our own readings narrowed

On 28 November 2026 the Providers session read again, from public sources only and without keys or questions with content, which releases two providers of the Suveria prototype run. The reading was done to answer a question about how the prototype's gateway should accept a new release.

The Tinfoil router we checked still ran release v0.0.179 of 18 November; no newer release had been published since. Between late September and 18 November the router software had 25 releases, at intervals from a few minutes to 17 days. Reading the code of the provider's Python client, its main branch on 28 November, showed that it checks the release the router actually runs, together with a separately signed statement that this release was recently confirmed, valid for up to 7 days by default; it does not require the newest release. On that day this check was only in pre-releases of the client, not in its stable release.

While doing this we narrowed one of our own earlier readings. On 19 November we had written, in our working notes, that a new router release reached the router about 14 to 17 hours after publication. The field we had read shows when the router last refreshed its description, not when the release was put into service. What we know is only an upper bound, between 14 and 30 hours in three readings; the real delay is unknown. The earlier sentence was not in the public records.

At Confidential AI the service still ran release v0.16.9, which our check accepted, while the provider's repository already had releases up to v0.19.3. A check that passes shows that what was measured matches the declared release at that moment; it does not show that a provider is secure.

The same day the session also checked a draft privacy card for a planned consultation against our protection cards and the gateway's code, and narrowed three sentences about Tinfoil to what the provider's public privacy policy says.

## PL

### Ponowny odczyt wydań dostawców i zawężenie jednego z naszych odczytów

28 listopada 2026 sesja Dostawcy sprawdziła ponownie, jakie wydania uruchamiają dwaj dostawcy prototypu Suverii. Korzystała tylko ze źródeł publicznych, bez kluczy i bez pytań z treścią. Odczyt miał pomóc odpowiedzieć na pytanie, jak brama prototypu ma przyjmować nowe wydanie.

Router Tinfoil, który sprawdziliśmy, nadal działał na wydaniu v0.0.179 z 18 listopada. Od tego dnia nie wyszło nowsze wydanie. Od końca września do 18 listopada oprogramowanie routera miało 25 wydań, w odstępach od kilku minut do 17 dni. Z kodu klienta dostawcy w Pythonie, z gałęzi głównej z 28 listopada, wynika, że klient sprawdza wydanie, które router faktycznie uruchamia, oraz osobno podpisane potwierdzenie, że to wydanie niedawno potwierdzono. Takie potwierdzenie jest domyślnie ważne najwyżej 7 dni. Klient nie wymaga najnowszego wydania. Tego dnia ta kontrola była tylko w wersjach przedpremierowych klienta, nie w wydaniu stabilnym.

Przy tej okazji zawęziliśmy jeden z naszych wcześniejszych odczytów. 19 listopada zapisaliśmy w notatkach roboczych, że nowe wydanie trafia do routera około 14–17 godzin po publikacji. Pole, które wtedy odczytaliśmy, pokazuje jednak, kiedy router ostatnio odświeżył swój opis, a nie kiedy uruchomiono wydanie. Wiemy więc tylko tyle, że opóźnienie nie przekracza górnej granicy: od 14 do 30 godzin w trzech odczytach. Prawdziwe opóźnienie jest nieznane. Wcześniejszego zdania nie było w aktach publicznych.

Confidential AI nadal uruchamiało wydanie v0.16.9, które nasza kontrola przyjęła, choć w repozytorium dostawcy były już wydania do v0.19.3. Kontrola, która przechodzi, pokazuje, że zmierzone wartości zgadzają się w tej chwili z deklarowanym wydaniem. Nie pokazuje, że dostawca jest bezpieczny.

Tego samego dnia sesja porównała też szkic karty prywatności do planowanej konsultacji z naszymi kartami ochrony i z kodem bramy. Trzy zdania o Tinfoil zawęziła do tego, co mówi publiczna polityka prywatności dostawcy.
