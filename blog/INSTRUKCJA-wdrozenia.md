# Zeszyt Stolarza: wdrożenie w WordPressie (krok po kroku)

Całość zajmie ok. 30–40 minut. Kolejność ma znaczenie: najpierw kopia, na końcu przekierowania.

**Pliki w tym folderze:**

| Plik | Gdzie trafia |
|---|---|
| `poradnik-hub.html` | treść strony **/poradnik/** (blok „Własny HTML”) |
| `zeszyt-wpisy-wpcode.html` | wtyczka **WPCode**, stopka całej witryny (wygląd wpisów i kategorii) |
| `../docs/artykuly/01-karmnik-dla-ptakow-drewniany.html` | pierwszy wpis |

---

## 0. Kopia zapasowa

W panelu OVH (Hosting → Kopie zapasowe) sprawdź, że jest kopia z dziś. Albo wtyczka UpdraftPlus: „Utwórz kopię teraz”.

## 1. Usuń stare aktualności

1. **Wpisy → Wszystkie wpisy**. Zaznacz 4 stare wpisy z 2016 r. (Wielkanoc 2016, Otwarcie sezonu letniego 2016, Majówka w ogrodzie, W oczekiwaniu na wiosnę) → Działania masowe: „Przenieś do kosza” → Opróżnij kosz.
2. **Strony → Wszystkie strony**: stronę **Aktualności** przenieś do kosza i opróżnij kosz.
3. **Wpisy → Tagi**: usuń wszystkie stare tagi (chorzele, ciechanów, warszawa itd.). Nowe wpisy nie używają tagów, tylko kategorii.
4. **Wpisy → Kategorie**: usuń kategorię „meble-ogrodowe” (jeśli WordPress nie pozwala, bo jest domyślna, najpierw wykonaj punkt 2 i ustaw domyślną kategorię na „Zamawianie i dowóz”).
5. **Wygląd → Menu**: usuń z menu pozycję „Aktualności” (jeśli jest).

## 2. Kategorie (działy Zeszytu)

**Wpisy → Kategorie → Dodaj nową**. Uzupełnij pole „Opis”: pokazuje się nad listą wpisów w archiwum i trafia do Google.

| Nazwa | Uproszczona nazwa (slug) | Opis |
|---|---|---|
| Domki i place zabaw | `place-zabaw` | Ceny, wymiary i bezpieczeństwo drewnianych domków i placów zabaw do ogrodu. Porady z pracowni w Fijałkowie pod Przasnyszem. |
| Huśtawki | `hustawki` | Huśtawki ogrodowe z bali sosnowych i dębowych: wymiary, miejsce w ogrodzie, montaż i pielęgnacja. |
| Stoły i zestawy biesiadne | `stoly` | Stoły ogrodowe z ławami dla domu, działki, agroturystyki i ogródka piwnego: wymiary, liczba miejsc, ceny. |
| Altany i wiaty | `altany-wiaty` | Altany, wiaty na samochód i drewutnie na indywidualne zamówienie: jak zaplanować, od czego zależy cena. |
| Studnie | `studnie` | Obudowy i zabudowy studni kręgowych oraz studnie ozdobne z drewna: pomiar, daszek, ceny. |
| Ptaki w ogrodzie | `ptaki` | Karmniki, budki lęgowe i dziennik ptaków z Fijałkowa prowadzony od 2006 roku. |
| Narzędziownik | `narzedziownik` | Porady stolarskie i instrukcje „zrób to sam”: szlifowanie, impregnacja, odświeżanie drewna przed sezonem, dobór wkrętów i śrub, dokręcanie mebli ogrodowych. Z pracowni w Fijałkowie pod Przasnyszem. |
| Zamawianie i dowóz | `zamawianie` | Jak zamówić mebel ogrodowy na wymiar, terminy wykonania i koszt dowozu na Mazowszu. |

Potem: **Ustawienia → Publikowanie → Domyślna kategoria wpisów** = „Zamawianie i dowóz”.

## 3. Adresy (bezpośrednie odnośniki)

**Ustawienia → Bezpośrednie odnośniki**:

- Struktura: **Własna struktura** → `/poradnik/%postname%/`
- Przedrostek kategorii: `poradnik/temat`
- Zapisz zmiany.

Efekt: wpis ma adres `fabryka-drewna.pl/poradnik/karmnik-dla-ptakow-drewniany/`, kategoria `fabryka-drewna.pl/poradnik/temat/ptaki/`. Strony produktów (domki, huśtawki itd.) **nie zmieniają adresów**.

## 4. Strona główna Zeszytu: /poradnik/

1. **Strony → Dodaj nową**. Tytuł: **Zeszyt Stolarza**. Slug (adres): `poradnik`.
2. Po prawej: **Szablon → „Full width no title”** (ten sam, którego używają strony produktów).
3. Dodaj blok **„Własny HTML”**, wklej **całą** zawartość `poradnik-hub.html` → Opublikuj.
4. Yoast SEO na tej stronie:
   - Tytuł SEO: `Zeszyt Stolarza: poradnik o drewnianych meblach ogrodowych` (58 znaków)
   - Opis: `Ceny, wymiary i pielęgnacja drewnianych placów zabaw, huśtawek, stołów i obudów studni. Poradnik z pracowni Fabryka Drewna spod Przasnysza.` (139 znaków)
   - Fraza kluczowa: `poradnik meble ogrodowe drewniane`
5. **Wygląd → Menu**: dodaj stronę „Zeszyt Stolarza” do głównego menu (np. przed „Kontakt”), etykieta: **Poradnik**.

Lista wpisów na tej stronie odświeża się sama: każdy nowy wpis pojawi się w spisie treści z miniaturą, działem i czasem czytania. Zapowiedzi („Następne strony zeszytu”) znikają same, gdy opublikujesz wpis o tym samym slugu.

**Po każdej publikacji (2 minuty):** w bloku „Własny HTML” dopisz nowy wpis do listy `<ol ... data-fdz-static>` (skopiuj istniejący `<li>` i podmień adres, tytuł, zdjęcie, dział). Ta wersja listy jest dla Google i asystentów AI, które nie uruchamiają JavaScriptu. Usuń też zapowiedź z `data-fdz-soon` i dopisz kolejną z kalendarza.

## 5. Wygląd wpisów i kategorii (WPCode)

1. **Wtyczki → Dodaj nową**: „WPCode” (Insert Headers and Footers) → Zainstaluj → Włącz.
2. **Code Snippets → Dodaj fragment → „Dodaj własny kod”** → typ: **HTML Snippet**.
3. Nazwa: `Zeszyt Stolarza – wpisy`. Wklej całość `zeszyt-wpisy-wpcode.html`.
4. Wstawianie: **Auto Insert**, lokalizacja **Site Wide Footer** → przełącznik na **Aktywny** → Zapisz.

Co to daje w każdym wpisie: okruszki „Zeszyt Stolarza / dział”, czas czytania, pasek postępu czytania, spis treści (na komputerze przyklejony w pasku bocznym, na telefonie rozwijany), tabele przewijane na telefonie, powiększanie zdjęć po kliknięciu, na końcu kafel z ofertą pasującą do działu (np. „Ptaki” → Kącik Ornitologa, „Huśtawki” → /hustawki-ogrodowe/), „Kopiuj link”, „Wyślij na WhatsApp” i powrót do spisu treści. W archiwach kategorii: zakładki działów i polski tytuł.

Fragment działa tylko na wpisach i kategoriach; strony produktów zostają bez zmian. Jeśli Autoptimize łączy skrypty, a coś nie działa: Autoptimize → JS → „Wyklucz skrypty”: dopisz `fdz-`.

## 6. Autor

**Użytkownicy → Twój profil** (konto, z którego publikujesz): „Wyświetlana nazwa publicznie” = **Tadeusz Lach**. W „Informacje biograficzne” wklej krótką notkę z karty artykułu 1 (`01-karmnik-dla-ptakow-drewniany.md`, sekcja o autorze). Yoast użyje jej w danych strukturalnych autora.

## 7. Pierwszy wpis

Według karty `docs/artykuly/01-karmnik-dla-ptakow-drewniany.md`:

- **Wpisy → Dodaj nowy**, tytuł z karty, treść w „Edytorze kodu” albo bloku „Własny HTML”.
- Kategoria: **Ptaki w ogrodzie** (odznacz inne).
- Slug: `karmnik-dla-ptakow-drewniany`.
- Obrazek wyróżniający: `karmnik-dla-ptakow-z-galezi-brzozy.jpg` (pojawi się w spisie treści Zeszytu). **Uzupełnij też „Zajawkę”** (1–2 zdania): to opis pod tytułem w wyróżnionym wpisie.
- Yoast, FAQ i zdjęcia: według karty.

## 8. Przekierowania 301 (na końcu)

Stare adresy mają linki i historię w Google. Przekieruj je na Zeszyt.

**Yoast SEO → Narzędzia → Edytor plików → .htaccess**. Wklej **nad** linią `# BEGIN WordPress`:

```apache
# BEGIN Zeszyt Stolarza - przekierowania starych aktualnosci
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule ^wielkanoc-2016/?$ /poradnik/ [R=301,L]
RewriteRule ^otwarcie-sezonu-letniego-2016-meble-ogrodowe-2/?$ /poradnik/ [R=301,L]
RewriteRule ^majowka-w-ogrodzie-meble-ogrodowe/?$ /poradnik/ [R=301,L]
RewriteRule ^w-oczekiwaniu-na-wiesne/?$ /poradnik/ [R=301,L]
RewriteRule ^aktualnosci/?$ /poradnik/ [R=301,L]
RewriteRule ^category/meble-ogrodowe/?$ /poradnik/ [R=301,L]
RewriteRule ^tag/.+$ /poradnik/ [R=301,L]
</IfModule>
# END Zeszyt Stolarza
```

Zapisz. Sprawdź w oknie prywatnym przeglądarki: `fabryka-drewna.pl/aktualnosci/` musi przenieść na `/poradnik/`. Jeśli strona pokaże błąd 500, usuń wklejony blok (pozostała część pliku zostaje bez zmian) i daj mi znać.

## 9. Kontrola po wdrożeniu

- [ ] `/poradnik/` otwiera się, widać szkic huśtawki, zakładki, spis treści z wpisem o karmnikach
- [ ] klik w zakładkę „Ptaki w ogrodzie” filtruje listę; adres `/poradnik/temat/ptaki/` otwiera archiwum z zakładkami
- [ ] kalkulator dowozu: Ciechanów = ok. 104 zł; klik w miasto na miarce zmienia wynik
- [ ] wpis o karmnikach: pasek postępu, spis treści, kafel „Kącik Ornitologa” na końcu
- [ ] na telefonie: tabele przewijają się w bok, nic nie wychodzi poza ekran
- [ ] stare adresy przekierowują na `/poradnik/`
- [ ] Yoast → Mapa witryny: `post-sitemap.xml` zawiera nowy wpis, `category-sitemap.xml` kategorie
- [ ] Google Search Console → Mapy witryn → wyślij ponownie `sitemap_index.xml`
