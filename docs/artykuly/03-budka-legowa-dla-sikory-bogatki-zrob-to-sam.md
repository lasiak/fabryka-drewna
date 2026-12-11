# Artykuł 3: karta publikacji (Narzędziownik, „Zrób to sam” nr 1)

**Plik z treścią:** `03-budka-legowa-dla-sikory-bogatki-zrob-to-sam.html` (ok. 1500 słów, 3 rysunki SVG wbudowane w kod)
**Data publikacji:** do ustalenia. Proponuję przed 15 lutego 2027, bo budki wiesza się do końca lutego, a tekst musi zdążyć się zaindeksować. Najlepiej zaraz po artykule o karmnikach.

## 1. Ustawienia wpisu w WordPressie

| Pole | Wartość |
|---|---|
| Tytuł wpisu (H1) | Budka lęgowa dla sikory bogatki: zrób to sam. Wymiary, rozkrój deski i montaż krok po kroku |
| Adres (slug) | `budka-legowa-dla-sikory-bogatki-zrob-to-sam` → `/poradnik/budka-legowa-dla-sikory-bogatki-zrob-to-sam/` |
| Kategoria | Narzędziownik (`narzedziownik`), tylko ta jedna |
| Autor | Tadeusz Lach (do potwierdzenia, jak w art. 1 i 2) |
| Obrazek wyróżniający | **do decyzji (pkt 5).** Nie mamy zdjęcia gotowej budki dla bogatki. |
| Zajawka (excerpt) | Budka dla sikory bogatki z jednej deski: otwór 33 mm, wymiary według Lasów Państwowych, rozkrój, 10 kroków montażu i rysunki z wymiarami. Pierwsza instrukcja „zrób to sam” w Narzędziowniku. |

**Ważne przy wklejaniu:** wklej cały plik w edytorze kodu (albo w blok „Własny HTML”). Na górze jest blok `<style id="zeszyt-rys-css">` z wyglądem rysunków (papier w kratkę, ołówek, czerwone wymiary). Bez niego rysunki będą bez tła i z czarnymi wymiarami. Ukryty znacznik `<span hidden data-fdz-cta …>` zmienia przycisk na końcu wpisu na „Wolisz gotową budkę? Budka dla sikory bogatki od 99 zł” z linkiem do Kącika Ornitologa (działa po wklejeniu nowej wersji fragmentu WPCode).

## 2. Yoast SEO

| Pole | Wartość | Długość |
|---|---|---|
| Fraza kluczowa | `budka lęgowa dla sikory` | |
| Tytuł SEO | Budka lęgowa dla sikory bogatki: wymiary, zrób to sam | 53 znaki |
| Meta opis | Budka dla sikory bogatki krok po kroku: otwór 33 mm, wymiary według Lasów Państwowych, rozkrój z 1,5 m deski, rysunki i montaż. Porady stolarza. | 144 znaków |

Frazy poboczne, które są w tekście: budka dla sikory wymiary, budka lęgowa zrób to sam, jak zrobić budkę lęgową, otwór w budce dla sikory, budka dla bogatki, w którą stronę powiesić budkę.

## 3. Struktura SEO i GEO (zgodność ze standardem z planu)

| Punkt standardu | Jak jest zrobiony |
|---|---|
| Odpowiedź na górze (40–60 słów) | 55 słów: otwór, dno, głębokość, deska, kiedy i jak powiesić |
| Zdanie o firmie w 1. akapicie | „Fabryka Drewna to rodzinna pracownia z Fijałkowa pod Przasnyszem (Mazowsze)…” |
| Autor i data | linijka autora w treści, data z WordPressa |
| Tabela z danymi | tabela wymiarów (typ A, tabela 30 Instrukcji ochrony lasu), tabela materiałów, lista elementów do cięcia |
| FAQ 4–6 pytań + FAQPage | 6 pytań, kod w pkt 6 |
| Akapit lokalny | odbiór w Fijałkowie pod Przasnyszem, dowóz z innym zamówieniem |
| Linki | /ornitolog/ w pierwszych 150 słowach, CTA z telefonem i WhatsApp, link do art. 1 (karmniki) |
| Własne materiały | 3 rysunki techniczne w skali, wykonane dla tego wpisu (licencja własna, bez podpisów źródeł) |
| Źródła | Instrukcja ochrony lasu (LP), Kącik Ornitologa |
| Tytuł ≤ 60, opis ≤ 155, slug bez roku | 53 / 144 / tak |

## 4. Rysunki

| Rysunek | Co pokazuje |
|---|---|
| Rys. 1 | Widok z przodu i z boku: otwór 33 mm, 247 mm od dołu do środka otworu, wysokości 290/330 mm, daszek z okapem |
| Rys. 2 | Rozkrój deski 1500 × 150 × 20 mm: dwa boki-trapezy ułożone na zakładkę, tył, przód, dno |
| Rys. 3 | Przód od środka (nacięcia, oś obrotu, wkręt blokujący) i dno z 4 otworami odpływowymi |

Na telefonie rysunki 1 i 2 przewijają się w bok (z podpisem „przesuń rysunek w bok”), żeby wymiary pozostały czytelne. Sprawdzone w podglądzie na 390 px i 1280 px.

## 5. Do decyzji przed publikacją

1. **Obrazek wyróżniający.** Propozycje, od najlepszej:
   - zdjęcie budki zbudowanej według tej instrukcji (najlepsze dla Google Discover i zaufania, wymaga zrobienia budki i zdjęcia);
   - zrzut Rys. 1 na kratce jako JPG 1200 × 800 (mogę go przygotować, jeśli chcecie);
   - zdjęcie „budka na pasach” z biblioteki mediów (CC0, już wgrane), ale to nie jest budka dla bogatki.
2. **Cena 99 zł** za budkę dla bogatki i modraszki: potwierdźcie, że obowiązuje w 2027.
3. **Autor:** Tadeusz Lach, jak w pozostałych wpisach.
4. Tekst podaje kierunek wschód lub południowy wschód. Strona /ornitolog/ nadal mówi „wschód lub północny wschód”: poprawcie ją, żeby oba miejsca mówiły to samo.

## 6. Dane strukturalne FAQ

Jeśli FAQ nie jest blokiem Yoast, wklej ten kod w blok „Własny HTML” na końcu wpisu:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Jaki otwór ma budka dla sikory bogatki?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "33 mm, w praktyce 32–34 mm. To budka typu A według „Instrukcji ochrony lasu” Lasów Państwowych. Taki sam otwór pasuje mazurkowi i wróblowi. Dla modraszki robi się mniejszy otwór, 26–28 mm."
      }
    },
    {
      "@type": "Question",
      "name": "Jakie wymiary ma budka lęgowa dla bogatki?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Dno wewnątrz 11 × 11 cm, od dolnej krawędzi otworu do dna 21 cm, deska o grubości około 2 cm. Według naszego rysunku budka ma z zewnątrz 15 cm szerokości, 15 cm głębokości i 29–33 cm wysokości, bez daszka."
      }
    },
    {
      "@type": "Question",
      "name": "Ile deski potrzeba na budkę lęgową?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Około 1,5 m deski 150 × 20 mm na boki, tył, przód i dno, do tego kawałek deski 200 mm szerokości na daszek i listwa montażowa 45 cm."
      }
    },
    {
      "@type": "Question",
      "name": "W którą stronę powiesić budkę dla sikor?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Otworem na wschód lub południowy wschód, na wysokości 2–5 m, pionowo albo lekko pochyloną do przodu. Przed otworem musi być wolny dolot."
      }
    },
    {
      "@type": "Question",
      "name": "Czy budkę lęgową można pomalować?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Tylko z zewnątrz, impregnatem bezpiecznym dla zwierząt, kilka tygodni przed powieszeniem. Wnętrza i okolicy otworu nie malujemy."
      }
    },
    {
      "@type": "Question",
      "name": "Czy przy otworze budki potrzebny jest patyczek?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Nie. Ptakom nie jest potrzebny, a ułatwia sroce i kunie dostęp do piskląt. Zamiast niego od środka pod otworem robi się nacięcia, po których młode wspinają się do wylotu."
      }
    }
  ]
}
</script>
```

Danych `HowTo` nie dodajemy: Google od 2023 r. nie pokazuje już wyników rozszerzonych dla instrukcji. Numerowana lista kroków w treści wystarczy, żeby modele AI cytowały kolejność montażu.

## 7. Linkowanie wewnętrzne

**Z tego artykułu:** `/ornitolog/` (2 razy, w tym w pierwszych 150 słowach), `/poradnik/karmnik-dla-ptakow-drewniany/`.

**Do tego artykułu dodajcie link:**
- na stronie `/ornitolog/`, przy budce dla bogatki: „Wolisz zrobić budkę sam? [Instrukcja z wymiarami i rysunkami](/poradnik/budka-legowa-dla-sikory-bogatki-zrob-to-sam/)”;
- w artykule o karmnikach (art. 1), w sekcji o budkach lęgowych: jedno zdanie z linkiem do tej instrukcji (mogę to dopisać po publikacji).

## 8. Lista kontrolna

- [ ] kategoria „Narzędziownik” założona (slug `narzedziownik`, opis w INSTRUKCJA-wdrozenia.md)
- [ ] nowa wersja fragmentu WPCode wklejona (nowa kategoria i przycisk z wpisu)
- [ ] wpis w kategorii „Narzędziownik”, slug jak wyżej
- [ ] obrazek wyróżniający i zajawka ustawione
- [ ] Yoast: fraza, tytuł SEO, meta opis
- [ ] 3 rysunki widoczne, na telefonie przewijają się w bok
- [ ] przycisk na końcu wpisu prowadzi do /ornitolog/
- [ ] FAQ jako blok Yoast albo kod z pkt 6
- [ ] cena 99 zł potwierdzona
- [ ] na `/poradnik/`: wpis dopisany do listy `data-fdz-static` (zapowiedź z `data-fdz-soon` zniknie sama)
- [ ] link z `/ornitolog/` do instrukcji
- [ ] Search Console: „Sprawdź adres URL” → „Poproś o zindeksowanie”
