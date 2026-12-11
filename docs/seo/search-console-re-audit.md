# Zadanie: ponowny audyt Search Console

Instrukcja dla powtarzalnego uruchomienia. Nie jest to raport — raporty powstają w `docs/seo/search-console-audit-YYYY-MM-DD.md`.

## Kontekst stały

- **Właściwość Search Console:** `https://biuro-motylska.pl/` (uprawnienie `siteOwner`)
  - Nie używaj `sc-domain:biuro-motylska.pl` — ma uprawnienie `siteUnverifiedUser` i nie zwraca danych.
- **Typ wyszukiwania:** `web` · **data_state:** `all`
- **Cel biznesowy:** kwalifikowane zapytania od przedsiębiorców ze Zduńskiej Woli i okolic — telefon, e-mail, formularz kontaktowy. Nie optymalizuj średniej pozycji jako celu samego w sobie.
- **Katalog roboczy:** repozytorium `emilia-biuro-rachunkowe`, branch `master`.
- **Repozytorium jest publiczne** — nie zapisuj poświadczeń, tokenów ani danych mogących identyfikować klientów.

## Previous audit

```
docs/seo/search-console-audit-2026-10-14.md
```

**Przeczytaj ten plik przed odpytaniem Search Console.** Jeśli nie istnieje — zatrzymaj się i zgłoś dokładną brakującą ścieżkę. Nie uruchamiaj porównania bez zakotwiczenia w poprzednim raporcie.

## Co zostało wdrożone w poprzednim audycie

- **Data wdrożenia do repozytorium:** 2026-10-14 (audyt), dodatkowe poprawki 2026-10-20
- **Data publikacji na produkcję:** 2026-10-20 (scalone do `master`, commit `7a38886`)

| Plik | Zmiana |
| --- | --- |
| `index.html` | Nowy link kontekstowy w FAQ "Kiedy trzeba przejść na pełną księgowość?" → `/pelna-ksiegowosc`, kotwica "pełną księgowość" |
| `vat-jpk.html` | Nowe zdanie łączące ewidencję VAT z pełnymi księgami rachunkowymi → `/pelna-ksiegowosc`, kotwica "pełne księgi rachunkowe" |
| `kadry-i-place.html` | Nowe zdanie łączące listy płac z pełnymi księgami rachunkowymi → `/pelna-ksiegowosc`, kotwica "pełne księgi rachunkowe" |

Poprawki #1 (zapaść CTR na mobile na stronie głównej), #3 (świadome nic-nie-rób na `/kpir-ryczalt`), #4 (wizytówka Google/opinie, poza repo) i #5 (monitoring nowych zapytań) z audytu 2026-10-14 **nie zostały wdrożone** — patrz raport po szczegóły.

## Zmiany wdrożone po audycie 2026-10-14 (do uwzględnienia przy ocenie)

| Data publikacji | Commit | Zmiana | Dotyczy |
| --- | --- | --- | --- |
| 2026-10-30 | `3d61a20` | Strona główna: elementy hero (badge, H1, podtytuł, przyciski, statystyki) bez `reveal-up`, widoczne od pierwszego renderu (render delay LCP był 610 ms) | E4 (mobile CTR), wydajność |
| 2026-10-30 | `b2da7b8` | `script.js`: biblioteka `gtag.js` ładowana po zdarzeniu `load` | wydajność, pomiar GA4 |
| 2026-12-11 | `3430e2a` | Strona główna: sekcja "Cennik" (ewidencja ryczałtu od 250 zł, KPiR od 250 zł, księgi rachunkowe od 800 zł, kadry i płace od 70 zł za pracownika, wszystko netto) + wpis "Cennik" w menu. Karta "Księgi rachunkowe" dodaje kolejny link do `/pelna-ksiegowosc` | E2 (dodatkowy link), E4 (zmiana treści strony głównej) |
| 2026-12-11 | `59503a7` | Strona główna: poprawiona mapa (współrzędne i `place_id` w osadzonej mapie oraz w schema.org `geo`/`hasMap`) + przycisk "Wyznacz trasę" w sekcji kontaktu | SEO lokalne (GBP), bez wpływu na E2/E4 |
| 2026-12-11 | `29a847e` | Strona główna: podtytuł hero pod spółki z o.o. i przycisk "Księgowość dla spółek" (zamiast "Nasze usługi"); anchor linku do `/pelna-ksiegowosc` w karcie usługi zmieniony z "Pełna księgowość w Zduńskiej Woli" na "Prowadzenie ksiąg rachunkowych w Zduńskiej Woli" (też `aria-label`). `/ksiegowosc-spolki-zoo`: nowy lead i sekcja "Jak działa outsourcing księgowości spółki?" | E2 (zmiana anchora linku do `/pelna-ksiegowosc`), E4 (zmiana hero) |
| 2026-12-11 | `196794d` | Strona główna: nowa sekcja "Outsourcing księgowości" (4 karty, linki do `/ksiegowosc-spolki-zoo`); w cenniku nowa karta "Księgowość spółki z o.o." (wycena po analizie, link do `/ksiegowosc-spolki-zoo`) na górze, karty JDG niżej (kolejność: księgi rachunkowe, kadry i płace, KPiR, ryczałt); formularz: pierwsza opcja "Księgowość spółki z o.o. (outsourcing)"; baner CTA "firmy lub spółki" | E2 (nowe linki do `/ksiegowosc-spolki-zoo` konkurują wewnętrznie z `/pelna-ksiegowosc`), E4 (zmiana treści strony głównej) |

Stan danych na 2026-12-08 (okno 11.11–8.12 vs 14.10–10.11, orientacyjnie): 7 vs 11 kliknięć, 309 vs 275 wyświetleń, CTR 2,3% vs 4,0%, pozycja 6,8 vs 9,0. Strona główna 6 vs 10 kliknięć przy pozycji 5,1. `/pelna-ksiegowosc` poz. 32,4 (18 wyśw.), `/ksiegowosc-spolki-zoo` poz. 22,7 (18 wyśw.). Próbki są małe, więc to nie rozstrzyga E2 ani E4.

## Eksperymenty do rozstrzygnięcia

| ID | Segment | Baza (2026-09-14 → 2026-10-11) | KPI | Reguła decyzyjna | Status |
| --- | --- | --- | --- | --- | --- |
| E1 | `księgi przychodów i rozchodów zduńska wola` na `/kpir-ryczalt` | 17 wyśw., 0 klik., CTR 0%, poz. 3,8 | CTR i kliknięcia | — | **ZAMKNIĘTY: ODRZUCONY** (audyt 2026-10-14) — nie testować dalej na tej stronie bez nowych danych |
| E2 | `księgi rachunkowe zduńska wola` na `/pelna-ksiegowosc` | 10 wyśw., poz. 24 (siostrzane: `/ksiegowosc-spolki-zoo` 12,5, `/` 28,5) | Pozycja względna | **Wsparcie:** `/pelna-ksiegowosc` wyprzedza obie strony siostrzane. **Niejednoznaczne:** <20 wyśw. | **OTWARTY, zasilony nowymi linkami 2026-10-20; kolejny link dodany 2026-12-11 (karta "Księgi rachunkowe" w cenniku); tego dnia zmieniono też anchor linku w karcie usługi i dodano linki do `/ksiegowosc-spolki-zoo` (siostrzana strona)** — okno oceny liczyć od 2026-12-11, najwcześniej audyt po 2027-01-08 |
| E3 | `biuro rachunkowe zduńska wola` na `/` | 75 wyśw., 1 klik., CTR 1,33%, poz. 8,9 | Pozycja | Poz. < 15 | **ZAMKNIĘTY: WSPARTY** (pozycja) — ale kliknięcia/CTR na tej frazie pogorszyły się, patrz E4 |
| E4 | Mobile, strona `/` | 0 klik., 52 wyśw., CTR 0%, poz. 7,7 (2026-09-14→10-11) | CTR mobile | **Odrzucenie:** CTR nadal 0% przy ≥50 wyśw. i poz. ≤10 po dwóch kolejnych oknach | **OTWARTY** — od 2026-10-30 hero bez `reveal-up`, od 2026-12-11 doszły cennik, sekcja "Outsourcing księgowości" i zmieniony podtytuł hero (nacisk na spółki); wymaga ręcznej inspekcji żywego renderowania mobile (środowisko audytu nie ma dostępu do domeny) |

## Harmonogram

- **Status:** brak aktywnej automatyzacji. Próba założenia harmonogramu (CCR Routine, 2026-10-20) została usunięta tego samego dnia, ponieważ narzędzie `create_trigger` nie potrafiło przekazać konektora SearchConsole.ai do nowej sesji — automatyczny re-audyt bez niego nie zadziała. Jeśli chcesz to naprawić, trzeba założyć Routine ręcznie w interfejsie claude.ai (Routines UI), gdzie wiązanie konektorów działa poprawnie — tam konektor powinien się związać automatycznie.
- **Docelowa data następnego re-audytu (ręcznego lub automatycznego, gdy zostanie poprawnie założony):** 2026-11-17 (28 dni od publikacji poprawki #2 na produkcję, 2026-10-20)
- **Docelowy cykl:** co 28 dni od tej daty
- **Docelowa godzina:** 09:00, strefa `Europe/Warsaw`
- **Wymóg stabilności danych:** okno musi kończyć się przed `first_incomplete_date`, w praktyce co najmniej 3 dni przed uruchomieniem. Użyj `get_seo_audit_baseline` i potwierdź `data_quality.stable_window`.
- **Uwaga dla przyszłego przebiegu:** po zakończeniu audytu i ewentualnym wdrożeniu poprawek, zaplanuj kolejne uruchomienie za 28 dni od **daty publikacji na produkcję**, nie od daty samego audytu — scalanie do `master` i wdrożenie bywają opóźnione względem napisania raportu (tak jak tutaj: audyt 2026-10-14, wdrożenie 2026-10-20).

## Przebieg

1. Przeczytaj raport wskazany w **Previous audit**. Wypisz jego okna, metryki, ustalenia i status eksperymentów.
2. Przeczytaj playbook: `searchconsole://guides/seo-analysis-playbook`.
3. Odpytaj Search Console tą samą właściwością, typem wyszukiwania, `data_state` i definicjami okien. Każdą wymuszoną zmianę metodologii opisz jawnie.
4. Pobierz dane pogrupowane po: `query`, `page,query`, `device`, `country` oraz osobno `searchAppearance` (Google wymaga, by był jedynym wymiarem). Używaj `fetch_all=true` z rozsądnym `max_rows` i sprawdź `pagination.coverage`.
5. **Odfiltruj szum przed analizą CTR:**
   - zapytania zawierające operatory `-site:` to ruch narzędzi automatycznych, nie użytkowników;
   - `motyle zduńska wola` to kolizja nazwiska z owadami — nigdy nie skonwertuje.
6. Sprawdź indeksację (`check_indexing_issues`, partiami do 3–4 URL-i, bo `batch_url_inspection` bywa niestabilne) oraz stan sitemapy.
7. Porównaj z poprzednim audytem i **oznacz każdą pozycję etykietą**: `poprawa`, `pogorszenie`, `bez zmian`, `niejednoznaczne`. Rozstrzygnij otwarte eksperymenty (E2, E4) według reguł powyżej.
8. Wdróż bezpieczne, poparte dowodami zmiany w repozytorium **tylko po akceptacji użytkownika** — ten re-audyt sam w sobie nie jest automatycznym przyzwoleniem na zmiany w kodzie, chyba że sesja wywołująca go otrzymała wyraźne `execute_now`.
9. Zapisz nowy raport `docs/seo/search-console-audit-YYYY-MM-DD.md` z bieżącą datą.
10. **Zaktualizuj pole `Previous audit` w tym pliku** na ścieżkę nowego, zweryfikowanego raportu, oraz pole **Harmonogram** o datę kolejnego uruchomienia liczoną od faktycznej daty wdrożenia na produkcję.

## Zasady

- Zadanie musi zebrać **świeże dane z Search Console**. Nie porównuj samych plików Markdown.
- Odróżniaj fakty od hipotez. Nie opisuj korelacji jako przyczyny.
- Szereguj straty według bezwzględnej liczby kliknięć, nie procentów.
- Nie twórz planu dzień po dniu ani 30-dniowego harmonogramu wdrożeń.
- Zapytaj przed wdrożeniem na produkcję, publikacją, zmianami destrukcyjnymi i mutacjami systemów zewnętrznych.
- Nie twierdź, że SearchConsole.ai cokolwiek zmieniło — dostęp jest wyłącznie do odczytu.
- Nie twórz ponownie `docs/seo/search-console-weekly-history.md` ani harmonogramu cotygodniowych migawek — ta funkcja była świadomie odrzucona dwukrotnie (usunięta 2026-09-01, potwierdzona odmowa 2026-10-20). Jeśli użytkownik poprosi o nią ponownie w przyszłości, potraktuj to jako nową, wyraźną decyzję i zapytaj wprost, zanim ją odtworzysz.
