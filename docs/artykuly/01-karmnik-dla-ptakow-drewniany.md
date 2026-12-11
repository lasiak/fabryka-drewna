# Karta publikacji nr 1: karmnik dla ptaków drewniany

Treść do wklejenia: `01-karmnik-dla-ptakow-drewniany.html` (ok. 1480 słów). Blog: **Zeszyt Stolarza** (`/poradnik/`). Planowana publikacja: **15.12.2026**.

## 1. Ustawienia wpisu w WordPressie

| Pole | Wartość |
|---|---|
| Tytuł wpisu (H1) | Karmnik dla ptaków drewniany czy budka lęgowa? Co wybrać i kiedy powiesić |
| Adres (slug) | `karmnik-dla-ptakow-drewniany` → pełny adres `/poradnik/karmnik-dla-ptakow-drewniany/` |
| Kategoria | Ptaki w ogrodzie (`ptaki`) |
| Autor | Tadeusz Lach (*osobne konto autora w WP z biogramem, patrz pkt 4*) |
| Obrazek wyróżniający | `karmnik-dla-ptakow-z-galezi-brzozy.jpg` z biblioteki mediów (patrz pkt 3) |
| Zajawka (excerpt) | Karmnik to zimowa stołówka, budka to dom na wiosnę. Podpowiadamy, jaki drewniany karmnik wybrać, gdzie go postawić i czym karmić ptaki. Porady z ogrodu w Fijałkowie. |

## 2. Yoast SEO

| Pole | Wartość | Długość |
|---|---|---|
| Fraza kluczowa | karmnik dla ptaków drewniany | |
| Tytuł SEO | Karmnik dla ptaków drewniany: jaki wybrać i gdzie postawić | 58 znaków |
| Meta opis | Drewniany karmnik z daszkiem czy budka lęgowa? Gdzie postawić karmnik, czym karmić ptaki zimą i czego nie dawać. Karmniki z pracowni od 149 zł. | 143 znaki |
| Frazy poboczne (Yoast Premium lub do kontroli) | karmnik drewniany na słupku · karmnik dla ptaków stojący · budka lęgowa dla sikorek · czym karmić ptaki zimą · gdzie postawić karmnik |

**Fraza główna pojawia się:** w tytule SEO, w adresie, w H1 (jako „Karmnik dla ptaków drewniany”) i w tekście (słowo „karmnik” ok. 40 razy, naturalnie, bez upychania).

## 3. Zdjęcia (wstawione w treść)

Zdjęcia są już w kodzie artykułu (`<figure>` z opisem alt i podpisem). Wszystkie leżą w bibliotece mediów strony, nic nie trzeba wgrywać. Podpisy pod zdjęciami nie zawierają autora ani linków.

| Miejsce w tekście | Plik w `wp-content/uploads/` | Pochodzenie |
|---|---|---|
| Po wstępie (to samo zdjęcie ustaw jako obrazek wyróżniający) | `2026/12/karmnik-dla-ptakow-z-galezi-brzozy.jpg` | własne, Fabryka Drewna |
| „Karmnik a budka lęgowa”, pod tabelą | `2026/12/budki-legowe-w-lesie-na-drzewach-768x1024.jpg` | Aw58, CC BY-SA 4.0 |
| „Karmniki i budki z naszej pracowni”, na końcu | `2026/12/kowalik-przy-budce-legowej.jpg` | hedera.baltica, CC BY-SA 2.0 |
| „Czym karmić ptaki” | `2016/03/modraszka.jpg` | własne, Fijałkowo |
| „Kalendarz”, pod tabelą | `2026/12/budka-legowa-mocowanie-na-pasach.jpg` | CC0 (domena publiczna) |
| „Z dziennika z Fijałkowa”, po akapicie o szpakach | `2026/12/szpak-karmi-mlode-w-budce-legowej.jpg` | hedera.baltica, CC BY-SA 2.0 |
| „Z dziennika z Fijałkowa” | `2026/12/gniazdo-kosa-z-piskletami-fijalkowo.jpg` | własne, Fijałkowo |
| „Z dziennika z Fijałkowa”, pod akapitem o mazurku | `2026/12/sojki-piskleta-gniazdo-fijalkowo.jpg` | własne, Fijałkowo |

**Podpis licencyjny:** zdjęcia na licencji CC BY-SA wymagają podania autora i licencji. Jest to jedna linijka na dole wpisu, pod źródłami (`<p class="zeszyt-zdjecia">`). Podpisy pod zdjęciami nie zawierają autora. Nie ma linków do Wikimedia Commons ani do stron autorów, są tylko odnośniki do treści licencji (rel="license nofollow"). **Nie usuwaj tej linijki**, dopóki te 3 zdjęcia są we wpisie.

## 4. Autor (E-E-A-T)

Biogram do profilu autora w WordPressie (Użytkownicy → Tadeusz Lach → „Informacje biograficzne”). Treść wyłącznie z Kącika Ornitologa:

> Tadeusz Lach, stolarz z Fabryki Drewna i obserwator ptaków. Urodził się w Rajczy w Beskidzie Żywieckim, od lat mieszka w Fijałkowie pod Przasnyszem. Od 2006 roku prowadzi dziennik ptaków na swojej działce: zapisał 70 gatunków i każdy lęg. Robi meble ogrodowe, budki lęgowe i karmniki.

**Do potwierdzenia przed publikacją:** czy Tadeusz zgadza się podpisać artykuł. Tekst jest pisany w pierwszej osobie, z jego perspektywy. Jeśli nie, zmieńcie autora na „Zespół Fabryki Drewna” i formy „piszę”, „zapisałem” na „piszemy”, „zapisaliśmy”.

## 5. Dane strukturalne

- Typ `Article` i autora (`Person`) generuje Yoast automatycznie. Nie dodawajcie ich ręcznie, bo powstanie duplikat.
- FAQ: najprościej przebudować sekcję „Najczęstsze pytania o karmniki” na **blok „FAQ” z Yoast** (wkleić 6 par pytanie–odpowiedź). Yoast sam doda `FAQPage`. Jeśli zostaje zwykły HTML, wklejcie poniższy kod w bloku „Własny HTML” na końcu wpisu:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "Kiedy wystawić karmnik dla ptaków?",
     "acceptedAnswer": {"@type": "Answer", "text": "Karmnik warto przygotować jesienią, a dokarmianie zacząć, gdy spadnie śnieg i chwyci mróz. Raz zaczęte dokarmianie prowadzimy regularnie, bo ptaki przyzwyczajają się do karmnika. Kończymy stopniowo na przedwiośniu, gdy zniknie śnieg."}},
    {"@type": "Question", "name": "Na jakiej wysokości ustawić karmnik?",
     "acceptedAnswer": {"@type": "Answer", "text": "Około 1,5 m nad ziemią, stabilnie, poza zasięgiem kota i w pobliżu krzewów, w których ptaki schowają się przed krogulcem. Przy oknie karmnik stawiamy bardzo blisko szyby albo daleko od niej."}},
    {"@type": "Question", "name": "Czy karmnik może stać obok budki lęgowej?",
     "acceptedAnswer": {"@type": "Answer", "text": "Lepiej nie. Przy karmniku jest tłoczno, a ptaki zakładające gniazdo potrzebują spokoju. Budki wieszamy z dala od karmnika, ścieżek i drzwi."}},
    {"@type": "Question", "name": "Czy można karmić ptaki chlebem?",
     "acceptedAnswer": {"@type": "Answer", "text": "Nie. Chleb nie ma dla ptaków wartości odżywczej, zawiera sól i fermentuje w żołądku. Według OTOP chleb można podać tylko w sytuacji awaryjnej. Lepsze są nasiona słonecznika, mieszanki ziaren i niesolona słonina."}},
    {"@type": "Question", "name": "Ile kosztuje drewniany karmnik z Fabryki Drewna?",
     "acceptedAnswer": {"@type": "Answer", "text": "Karmnik z gałęzi brzozy kosztuje od 149 zł, a karmnik domkowy na słupku od 219 zł. Budka lęgowa dla sikor kosztuje od 99 zł. Cenę budki dla szpaka, budki półotwartej i zestawów do ogrodu podajemy po rozmowie: 660 271 250."}},
    {"@type": "Question", "name": "Czy dowozicie karmniki i budki?",
     "acceptedAnswer": {"@type": "Answer", "text": "Karmniki i budki można odebrać w pracowni w Fijałkowie pod Przasnyszem albo zamówić dowóz razem z innym zamówieniem, na przykład z meblami ogrodowymi."}}
  ]
}
</script>
```

## 6. Linkowanie

**Z artykułu (już w treści):** `/ornitolog/` (2×), `/ptaki-lasow-i-ogrodow/`, `/kontakt/`, telefon, WhatsApp.

**Do artykułu (dodać po publikacji):**
- `/ornitolog/`: w sekcji „Drewniane budki lęgowe i karmniki od Fabryki Drewna” zdanie z linkiem: „Jak wybrać karmnik i gdzie go postawić, piszemy w Zeszycie Stolarza”.
- `/ptaki-lasow-i-ogrodow/`: w sekcji „Ustaw karmnik”.
- Strona główna: w bloku „Drobna architektura ogrodowa z drewna”, przy „Karmniki z gałęzi”.
- Gdy powstanie podstrona `/budki-legowe-i-karmniki/`, podmienić link w sekcji zakupowej artykułu z `/kontakt/` na nią.

## 7. Ujednolicenie danych na stronie (decyzje z 11.12.2026)

| Temat | Decyzja | Co zmienić na stronie |
|---|---|---|
| Gatunki z lęgami | **35** | Strona główna, sekcja „Ptasia ostoja w Fijałkowie”: „26 gatunków z lęgami na naszej działce” → **„35 gatunków z lęgami na naszej działce”** |
| Dziennik | prowadzony do dziś; lęgi z lat **2018–2026** zostaną dopisane z zeszytu | `/ornitolog/`: uzupełnić tabele „Szpaki w Fijałkowie: liczba lęgów” i „Dziennik lęgów według gatunku” o lata 2018–2026. Do tego czasu napis „20 lat dziennika” na stronie głównej jest prawdziwy, ale tabele kończą się na 2017. |
| Kierunek otworu budki | **wschód lub południowy wschód** | `/ornitolog/`, 3 miejsca (cytaty poniżej). Atlas `/ptaki-lasow-i-ogrodow/` już jest poprawny. Artykuł nr 1 jest już poprawiony. |

Trzy zdania w `/ornitolog/` do podmiany („północny” → „południowy”):
1. Wstęp: „Budkę wieszamy jesienią lub zimą na wysokości 2-5 m, otworem na wschód lub **północny** wschód, a stare gniazda usuwamy…”
2. Sekcja budowy budki, punkt „Wysokość 2-5 m, otwór na wschód”: „Otwór kierujemy na wschód lub **północny** wschód, z dala od pełnego słońca i zachodnich deszczów.”
3. FAQ „Na jakiej wysokości i w którą stronę wiesza się budkę?”: „Otwór kierujemy na wschód lub **północny** wschód, tak żeby budka nie stała w pełnym słońcu ani w ciągłym cieniu.”

**Uwaga:** wstęp `/ornitolog/` mówi zaraz potem, że wymiary budek są „według Instrukcji ochrony lasu Lasów Państwowych”. To dotyczy wymiarów, nie kierunku, więc po zmianie kierunku nic tu nie trzeba poprawiać. Kierunek będzie Waszą praktyką z Fijałkowa.

**Po dopisaniu lat 2018–2026:** sprawdzić, czy rekord szpaków (47 lęgów w 2017) nadal jest rekordem. Jeśli nie, poprawić liczbę w artykule nr 1 (akapit drugi), w `/ornitolog/` i na stronie głównej.

## 8. Lista kontrolna przed publikacją

- [ ] Tadeusz akceptuje podpis i treść (pkt 4)
- [ ] Zmiany z pkt 7 na stronie głównej i w `/ornitolog/`
- [ ] Ceny aktualne: karmnik z brzozy od 149 zł, domkowy od 219 zł, budka dla sikor od 99 zł
- [ ] 8 zdjęć widocznych we wpisie, linijka „Zdjęcia: …” na dole, obrazek wyróżniający ustawiony (pkt 3)
- [ ] Yoast: fraza, tytuł SEO, meta opis (pkt 2)
- [ ] FAQ jako blok Yoast albo JSON-LD (pkt 5)
- [ ] Linki zwrotne z `/ornitolog/`, `/ptaki-lasow-i-ogrodow/` i strony głównej (pkt 6)
- [ ] Po publikacji: Search Console → Sprawdzanie adresu URL → „Poproś o zindeksowanie”
