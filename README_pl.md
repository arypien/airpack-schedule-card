# AirPack — Ventilation Schedule Card

[🇬🇧 English](README.md) · **🇵🇱 Polski**

Karta **Lovelace** do tygodniowego harmonogramu wentylacji rekuperatora
**Thesslagreen AirPack**. Dla każdego dnia tygodnia pozwala edytować do czterech
**odcinków** wentylacji (godzina startu, intensywność, temperatura nawiewu), dobową
godzinę **początku wietrzenia** oraz globalny przełącznik pory roku **Zima / Lato** —
zapisując każdą zmianę bezpośrednio do encji Home Assistant.

![Podgląd karty](https://github.com/user-attachments/assets/3a6ac85e-68aa-4373-97a1-f70a267bf357)

![Home Assistant 2023.8+](https://img.shields.io/badge/Home%20Assistant-2023.8%2B-41BDF5?style=flat-square&logo=homeassistant&logoColor=white)
![Licencja: MIT](https://img.shields.io/badge/Licencja-MIT-green?style=flat-square)

---

## Wymagania

1. **Integracja AirPack** wystawiająca encje harmonogramu, np.
   [`ha_thesslagreen_airpack_usb`](https://github.com/arypien/ha_thesslagreen_airpack_usb)
   (Modbus RTU po USB/RS-485).
2. **Dostęp do internetu w przeglądarce** — karta importuje `lit-element@2.4.0`
   z unpkg.com, więc nie wczyta się na instalacji, której klienci nie mają wyjścia
   na świat.

Karta zapisuje wyłącznie standardowymi usługami: `time.set_value`,
`number.set_value` i `select.select_option`. Nic więcej nie jest wywoływane.

### Jakich encji oczekuje

| Rola | Domena | Przykład (`device_prefix: airpack_home`) |
|------|--------|-------------------------------------------|
| Przełącznik sezonu | `select` | `select.airpack_home_harmonogram_lato_zima` |
| Godzina startu odcinka | `time` | `time.airpack_home_winter_piatek_odcinek_1` |
| Intensywność odcinka | `number` | `number.airpack_home_zima_piatek_odc_1_intensywnosc` |
| Temp. nawiewu odcinka | `number` | `number.airpack_home_zima_piatek_odc_1_temp_nawiewu` |
| Początek wietrzenia | `time` | `time.airpack_home_zima_piatek_poczatek_wietrzenia` |

Oba sezony istnieją równolegle, więc pełny harmonogram AirPack Home to **183 encje**:
112 `number` (7 dni × 4 odcinki × intensywność/temperatura × 2 sezony), 70 `time`
(odcinki i początek wietrzenia × 2 sezony) oraz 1 `select` sezonu. Nazwy nie są
zaszyte: w trybie `manual` podajesz wzorce, w trybie `auto` karta sama przeszukuje
rejestr encji po prefiksie.

---

## Instalacja

### HACS

Karty **nie ma** w domyślnym katalogu HACS — dodaj ją jako repozytorium niestandardowe:

1. HACS → **Frontend** → ⋮ → **Repozytoria niestandardowe**.
2. Repozytorium: `https://github.com/arypien/airpack-schedule-card`, kategoria
   **Lovelace** → **Dodaj**.
3. Otwórz nowy wpis → **Pobierz**.
4. HACS zarejestruje zasób sam:
   `/hacsfiles/airpack-schedule-card/airpack-schedule-card.js`
   (typ **JavaScript module**).
5. Odśwież dashboard i dodaj kartę z listy kart.

### Ręcznie

1. Skopiuj `dist/airpack-schedule-card.js` do
   `<config>/www/airpack-schedule-card.js`.
2. **Edytuj dashboard → ⋮ → Zasoby → Dodaj zasób**:
   - URL: `/local/airpack-schedule-card.js`
   - Typ: **JavaScript module**
3. Odśwież przez `Ctrl+Shift+R` i dodaj kartę z listy.

> ⚠️ **Podmieniłeś plik, a karta zachowuje się jak stara wersja?**
> Dwa zwykłe podejrzani, w tej kolejności:
> 1. Został **`airpack-schedule-card.js.gz`** obok pliku `.js` — Home Assistant podaje
>    przeglądarkom wersję prekompresowaną, więc świeży `.js` jest ignorowany, choć
>    `curl` bez `Accept-Encoding: gzip` pokazuje nowy plik. Usuń stary `.gz`
>    (albo wygeneruj go ponownie z nowego pliku).
> 2. Cache przeglądarki. Podbij URL zasobu (`…airpack-schedule-card.js?v=2`)
>    i odśwież twardo przez `Ctrl+Shift+R`.

---

## Konfiguracja

Karta działa **bez żadnej konfiguracji** — szuka prefiksu `airpack_home`. Edytor
wizualny (menu ⋮ → *Edytuj*) wystawia te same opcje.

### Minimum

```yaml
type: custom:airpack-schedule-card
```

### Tryb auto z innym prefiksem urządzenia

```yaml
type: custom:airpack-schedule-card
entity_mode: auto
device_prefix: airpack_home   # fragment wspólny dla wszystkich entity_id
```

### Tryb manual — jawne wzorce

```yaml
type: custom:airpack-schedule-card
entity_mode: manual
entities:
  season:      select.airpack_home_harmonogram_lato_zima
  episodeTime: time.airpack_home_{seasonTime}_{day}_odcinek_{n}
  intensity:   number.airpack_home_{season}_{day}_odc_{n}_intensywnosc
  temp:        number.airpack_home_{season}_{day}_odc_{n}_temp_nawiewu
  ventilation: time.airpack_home_{season}_{day}_poczatek_wietrzenia
seasons:
  zima:
    timeKey: winter
    label: Zima
    option: Zima
    match: [zima, winter]
  lato:
    timeKey: summer
    label: Lato
    option: Lato
    match: [lato, summer]
```

**Placeholdery** we wzorcach encji:

| Placeholder | Znaczenie |
|-------------|-----------|
| `{season}` | klucz sezonu: `zima` / `lato` |
| `{seasonTime}` | klucz używany przez encje `time`: `winter` / `summer` |
| `{day}` | klucz dnia: `poniedzialek` … `niedziela` |
| `{n}` | numer odcinka: `1` … `4` |

### Opcje

| Opcja | Typ | Domyślnie | Opis |
|-------|-----|-----------|------|
| `entity_mode` | `auto` / `manual` | `auto` | Skan encji po prefiksie albo jawne wzorce |
| `device_prefix` | string | `airpack_home` | Wspólny fragment `entity_id` dla skanu auto |
| `language` | `auto` / `pl` / `en` | `auto` | Język UI (`auto` = język Home Assistant) |
| `title` | string | — | Tytuł nagłówka (domyślnie przetłumaczony) |
| `subtitle` | string | — | Podtytuł nagłówka (domyślnie prefiks urządzenia) |
| `theme` | `auto` / `dark` / `light` | `auto` | Motyw (`auto` = motyw dashboardu) |
| `width` | string | `640px` | Maks. szerokość karty, dowolna jednostka CSS |
| `font_size` | number | `14` | Bazowy rozmiar fontu w px — skaluje całą kartę |
| `density` | `compact` / `normal` / `comfy` | `normal` | Odstępy między wierszami |
| `show_reset` | boolean | `true` | Pokaż przycisk resetu do domyślnych |
| `reset_scope` | `day` / `season` | `day` | Reset bieżącego dnia albo wszystkich siedmiu |
| `vent_default_time` | string | `17:45` | Godzina wietrzenia ustawiana przez reset (`HH:MM`) |

---

## Zachowanie, o którym warto wiedzieć

**Zakresy suwaków pochodzą z encji.** `min`, `max` i `step` czytane są z atrybutów
(`10–100 %` i `10–45 °C` w dołączonej integracji), więc zmiana zakresów w integracji
nie zostawia karty ze starymi limitami. Stan poza zgłoszonym zakresem rozszerza suwak
zamiast być po cichu przycięty.

**`unknown` to nie `unavailable`.**
- `unknown` oznacza odcinek **wyłączony na urządzeniu** (rejestr `0xA200`). Wiersz jest
  przygaszony i przerywany, ale pozostaje **zapisywalny** — ustawienie godziny go włącza.
- `unavailable` (np. brak łącza RS-485) czyni wiersz tylko do odczytu z placeholderem;
  zapis jest odrzucany, zanim w ogóle powstanie wywołanie usługi.

**Nieudane zapisy są widoczne.** Jeśli Home Assistant odrzuci wywołanie, czerwony pasek
pokazuje encję i treść błędu przez 8 sekund, a wartość wraca do stanu encji — nic nie
przepada po cichu.

**Wykrywanie sezonu** czyta stan encji `select` i dopasowuje go do list `match`, więc
`Zima`, `winter` i `Winter` trafiają w ten sam tryb. Przełączenie przełącznika wywołuje
`select.select_option`.

**Reset do domyślnych** (przycisk wymaga drugiego kliknięcia w ciągu 4 s):

| Sezon | Odcinki (start / intensywność) | Temp. nawiewu |
|-------|--------------------------------|---------------|
| Zima | 06:00 / 60 %, 08:30 / 25 %, 16:00 / 40 %, 22:00 / 30 % | 22 / 20 / 22 / 20 °C |
| Lato | 07:30 / 30 %, 10:00 / 55 %, 15:00 / 45 %, 21:30 / 25 % | 20 / 18 / 20 / 18 °C |

Początek wietrzenia ustawiany jest na `vent_default_time`. Niedostępne encje są
pomijane, a ich lista trafia do konsoli przeglądarki.

---

## Rozwiązywanie problemów

| Objaw | Przyczyna / rozwiązanie |
|-------|-------------------------|
| Wybór karty mówi *Custom element doesn't exist* | Brak zasobu albo zły typ — musi być **JavaScript module**; sprawdź też, czy przeglądarka ma dostęp do unpkg.com |
| Karta pokazuje stary wygląd/wartości po podmianie pliku | Stary `…js.gz` podawany przez Home Assistant albo cache przeglądarki → patrz ostrzeżenie w *Instalacji* |
| Wiersze odcinków przygaszone z kreskami | Odcinek wyłączony na urządzeniu (`unknown`); ustaw godzinę, aby go włączyć |
| Wiersze wyszarzone z placeholderem „unavailable” | Integracja nie ma połączenia z rekuperatorem — sprawdź jej logi |
| Cała karta pusta z banerem ⚠ | Skan auto nic nie znalazł — sprawdź `device_prefix` albo przełącz na `entity_mode: manual` |
| UI po angielsku mimo polskiego dashboardu | Ustaw `language: pl`; `auto` idzie za językiem użytkownika Home Assistant |

---

## Rozwój

`dist/airpack-schedule-card.js` to źródło — pojedynczy, pisany ręcznie moduł ES,
bez etapu budowania:

```bash
git clone https://github.com/arypien/airpack-schedule-card.git
cd airpack-schedule-card
# edytuj dist/airpack-schedule-card.js
node --check dist/airpack-schedule-card.js
```

Test na żywej instalacji:

```bash
cp dist/airpack-schedule-card.js /ścieżka/do/homeassistant/config/www/airpack-schedule-card.js
# potem Ctrl+Shift+R — i upewnij się, że obok nie leży stary .js.gz
```

Przy każdym wydaniu podbij `CARD_VERSION` na górze pliku i dopisz wpis w
`CHANGELOG.md`; wersja jest wypisywana w konsoli przeglądarki przy wczytaniu.

---

## Licencja

[MIT](./LICENSE) · [Changelog](./CHANGELOG.md)
