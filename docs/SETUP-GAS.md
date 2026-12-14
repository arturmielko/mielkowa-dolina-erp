# README — Konfiguracja Google Apps Script (`gs.txt`)

Backend aplikacji ERP "Producent Serów". Działa na Google Apps Script powiązanym z arkuszem klienta. Ten dokument opisuje **co trzeba dostosować przed wdrożeniem u nowego klienta**.

---

## 1. Plik konfiguracyjny — sekcja KONFIGURACJA na górze `gs.txt`

Wszystkie wartości specyficzne dla klienta wyciągnięto na górę pliku jako stałe (`const`). Edytuj je, **nie ruszaj reszty kodu**.

| Stała | Co to | Domyślnie | Co wpisać u klienta |
|---|---|---|---|
| `BUDGET_SHEET_ID` | ID osobnego arkusza budżetowego (jeśli klient prowadzi osobno) | `""` | URL Sheet ID albo zostaw pusty |
| `FOLDER_DOKUMENTOW` | Nazwa folderu Drive na zdjęcia (paragony, dowody PZ) | `"ERP - Dokumenty"` | np. `"Serowarnia Kowalski - Dokumenty"` |
| `LIMIT_MAGAZYN_WIERSZY` | Ile ostatnich wierszy magazynu pobierać | `500` | Zwiększ jeśli klient ma > 500 PZ |

---

## 2. Konfiguracja LODÓWEK (zakresy temperatur)

Lodówki konfiguruje się **przez aplikację** (Baza Systemowa → Lodówki) **albo bezpośrednio w arkuszu `Dane_Systemowe`**:

| Kategoria | Nazwa | Wartość 1 | Wartość 2 | Wartość 3 (planowana częstotliwość pomiaru) |
|---|---|---|---|---|
| `LODOWKA` | Lodówka 1 — mleko | `2.0` (min °C) | `6.0` (max °C) | `2x rano i wieczor` |
| `LODOWKA` | Lodówka 2 — produkty | `0.0` | `4.0` | `1x wieczor` |
| `LODOWKA` | Zamrażarka | `-20.0` | `-15.0` | `1x rano` |

---

## 3. Kroki wdrożenia u nowego klienta

1. **Stwórz Google Sheets klienta**
   - Import → `arkusz-szablon.xlsx` (z tego folderu)
   - Sprawdź że wszystkie 17 arkuszy istnieje (Dane_Systemowe, Sprzedaz, ..., BazaWiedzy)
2. **Otwórz edytor Apps Script**
   - W arkuszu: `Rozszerzenia → Apps Script`
   - Usuń domyślny `function myFunction()`
3. **Wklej zawartość `gs.txt`** do pliku `Code.gs`
4. **Dostosuj sekcję KONFIGURACJA** (linie ~7-40) — patrz tabela w pkt 1
5. **Zapisz** (Ctrl+S)
6. **Wdróż jako Web App**
   - `Wdróż → Nowe wdrożenie → Typ: Aplikacja internetowa`
   - Wykonaj jako: `Ja (twoje konto)`
   - Dostęp dla: `Wszyscy` (tylko URL zna kto może wywoływać)
   - Kliknij Wdróż → autoryzuj uprawnienia → skopiuj URL
7. **Wklej URL** do `TENANT.webhook` w `MDvc7.0-cfo.html` (linia ~2120)
8. **Test** — otwórz aplikację, sprawdź czy dane się ładują

---

## 4. Co GAS robi automatycznie

Te arkusze GAS tworzy sam jeśli ich brakuje (z domyślną zawartością):

- `Słownik` — mapowanie słów-kluczy CFO (32 wpisy demo)
- `Cele` — cele roczne (5 wartości demo)
- `Marże` — marża % per kategoria (7 wpisów demo)
- `KosztyTypy` — klasyfikacja stałe/zmienne (6 wpisów demo)
- `BazaWiedzy` — nagłówki KB
- `Historia_Zuzycia` — audit log magazynu

Klient może edytować te wartości przez interfejs Google Sheets albo (dla `Słownik`/`Cele`/`Marże`/`KosztyTypy`) ręcznie w arkuszu — wszystkie są dynamicznie czytane przez CFO.

---

## 5. Lista funkcji w `gs.txt` (do orientacji)

| Funkcja | Co robi |
|---|---|
| `doGet(e)` | Endpoint JSONP — analityka CFO (`?period=&dateFrom=&dateTo=&callback=`) |
| `doPost(e)` | Endpoint ERP — zapis/odczyt operacyjny (`{modul: 'PobierzDane'/'Sprzedaz'/...}`) |
| `pobierzKonfiguracjeSystemu` | Czyta `Dane_Systemowe` + Magazyn + Zamówienia + Badania |
| `generujAnalitykeCFO` | Liczy KPI, struktury, heatmapa, mapa punktów (24 mies.) |
| `pobierzSlownikDynamicznie` | Mapowanie kategorii → kategorie CFO |
| `pobierzCeleRoczne` | Cele roczne |
| `pobierzMarzeKategorii` | Marża per kategoria |
| `pobierzKlasyfikacjeKosztow` | Stały/zmienny |
| `odejmijZMagazynu` | Auto-odejmuje surowce przy sprzedaży/produkcji |
| `sprawdzZdjecie` / `zapiszZdjecieWDrive` | Upload zdjęć (base64) do Drive (folder z `FOLDER_DOKUMENTOW`) |
| `dodajDoKB` / `pobierzZKB` | CRUD bazy wiedzy |

---

## 6. Troubleshooting

| Problem | Co sprawdzić |
|---|---|
| Brak danych w aplikacji | URL webhook w `TENANT.webhook` zgadza się z deploymentem? GAS wdrożony jako Web App z dostępem "Wszyscy"? |
| Timeout przy pobieraniu danych | Zmniejsz `LIMIT_MAGAZYN_WIERSZY` (np. do 200) jeśli arkusz Magazyn jest bardzo duży |
| Zdjęcia nie zapisują się na Drive | Apps Script ma autoryzowany dostęp do Drive? Folder `FOLDER_DOKUMENTOW` nie istnieje? (utworzy się automatycznie) |
| Błąd "permission denied" | Wdróż ponownie z opcją "Wykonaj jako: Ja" + "Dostęp: Wszyscy" |
