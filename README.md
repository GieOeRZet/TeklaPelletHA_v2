# PelletCAN dla Home Assistant

Integracja i dwie karty Lovelace do kotła pelletowego **Estyma igneoTouch**, połączonego z domową siecią przez moduł **PelletCAN** (ESP32-C6 + MCP2515, most do magistrali CAN kotła).

W jednej paczce:

- **integracja** – wykrywa moduł w sieci, parowanie, encje, diagnostyka, aktualizacja firmware modułu,
- **karta classic-card („panel 1:1”)** – wiernie odtwarza ekrany panelu kotła, z danymi na żywo,
- **karta modern-card („Modern Glass”)** – te same ekrany i funkcje w nowoczesnym, szklanym wyglądzie (jak aplikacja PelletCAN na Androida).

Karty ładują się same razem z integracją. Nie trzeba dodawać zasobów ręcznie.

## Zrzuty ekranu

Karta classic („panel 1:1”):

| Pulpit | Kocioł | Nastawy |
|---|---|---|
| ![Pulpit](img/klasyczna_pulpit.png) | ![Kocioł](img/klasyczna_kociol.png) | ![Nastawy](img/klasyczna_nastawy.png) |

Karta modern („Modern Glass”):

| Pulpit | Kocioł | Nastawy |
|---|---|---|
| ![Pulpit](img/modern_pulpit.png) | ![Kocioł](img/modern_kociol.png) | ![Nastawy](img/modern_nastawy.png) |

Zrzuty pochodzą z podglądu deweloperskiego z danymi przykładowymi, nie z prawdziwego kotła.

## Wymagania

- Home Assistant 2025.1 lub nowszy.
- Moduł PelletCAN w tej samej sieci co Home Assistant.
- [HACS](https://hacs.xyz) (zalecane).

## Instalacja

1. W HACS: menu ⋮ → **Niestandardowe repozytoria** → adres `https://github.com/GieOeRZet/TeklaPelletHA_v2`, kategoria **Integracja** → **Dodaj**.
2. Znajdź **PelletCAN** i wybierz **Pobierz**.
3. Zrestartuj Home Assistant.
4. **Ustawienia → Urządzenia i usługi**: moduł pojawia się sam. Jeśli nie, wybierz **Dodaj integrację → PelletCAN** i podaj adres modułu.
5. Wybierz **Sparuj** i wpisz hasło urządzenia (tylko przy pierwszym połączeniu).

Ręcznie: skopiuj `custom_components/teklapelletcanv2` do `/config/custom_components/` i zrestartuj Home Assistant.

## Uprawnienia: tylko odczyt albo odczyt i zapis

Uprawnienie wybierasz przy dodawaniu integracji i możesz je zmienić w **Rekonfiguruj**. W trybie „tylko odczyt” karty i encje pokazują dane, ale niczego nie zmieniają w kotle. Zapis nastaw wymaga trybu „odczyt i zapis”. Kocioł jest prawdziwym urządzeniem, więc włączaj zapis świadomie. Karty zapisują do kotła dopiero po zatwierdzeniu w oknie (OK), tak jak panel.

## Encje i opcje

- **Połączenie** i **Kocioł (CAN)** – czujniki stanu połączenia z modułem i z kotłem.
- Pozostałe encje (temperatury, nastawy, przełączniki, tryby) wybierasz sam w opcjach integracji: domyślnie powstaje tylko czujnik połączenia, żeby nie zaśmiecać Home Assistanta.
- Parametr, którego kocioł nie ma (zależy od wersji firmware kotła), ma encję w stanie „niedostępna”, a w kartach jest całkowicie ukryty.
- Odświeżanie: 2–60 s.
- **Firmware modułu**: encja aktualizacji pokazuje nową wersję. Instalacja z poziomu Home Assistanta działa w trybie „odczyt i zapis”.
- **Diagnostyka**: Urządzenie → ⋮ → Pobierz diagnostykę (wersje, RAM, sygnał Wi-Fi, stan magistrali; dane wrażliwe są maskowane).

## Karty

Classic (panel 1:1):

```yaml
type: custom:pelletcan-classic-card
# entry_id: ...       # tylko gdy masz kilka modułów
# level: 1            # opcjonalnie na sztywno; domyślnie poziom ustawia PIN wpisany w karcie
# screen: kociol      # opcjonalnie: otwórz od razu wybrany ekran
# mirror: true        # tryb lustra: tylko poziom 0 i zawsze bez zapisu
```

Modern:

```yaml
type: custom:pelletcan-modern-card
# entry_id: ...
# mode: auto          # auto (motyw HA) | dark | light
# level: 0
# screen: cwu:nastawy
# mirror: true
```

Starsze nazwy typów (`custom:teklapelletcan-card` i `custom:teklapelletcan-modern-card`) nadal działają, więc istniejące dashboardy nie wymagają zmian.

Ekrany do opcji `screen`: `home`, `menu`, `config`, `kociol`, `palnik`, `co1`–`co4`, `cwu`, `bufor`, `solary`, `kaskada`, `magazyn`, `alarmy`, `info`, `test_wyjsc`, `statystyki`, `siec`, `internet`, `program`. Dopisek `:nastawy` otwiera listę nastaw danego ekranu, na przykład `cwu:nastawy`.

**Tryb lustra (`mirror: true`)** jest przeznaczony do wspólnych widoków (tablet na ścianie, domownicy): karta pokazuje tylko to, co panel udostępnia bez PIN-u, i nigdy nic nie zapisuje do kotła.

Poziomy dostępu działają jak w panelu: bez PIN-u widzisz poziom 0, a po wpisaniu PIN-u w karcie (przycisk z kluczem) odblokowujesz kolejne poziomy nastaw.

## Czego nie sprawdzono

Integracja i karty były testowane w przeglądarce z atrapą danych i na prawdziwym module w Home Assistant, ale nie na każdej wersji firmware kotła. Jeśli coś u Ciebie wygląda inaczej niż na panelu albo brakuje parametru, zgłoś to w [Issues](https://github.com/GieOeRZet/TeklaPelletHA_v2/issues) z opisem wersji kotła i zrzutem ekranu.

## Powiązane

- Aplikacja na Androida i firmware modułu: osobne repozytoria projektu PelletCAN.

Historia zmian: [CHANGELOG.md](CHANGELOG.md).
