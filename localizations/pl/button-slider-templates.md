---
title: Szablony przycisków i suwaków
description: >-
  Nadaj wszystkim przyciskom lub suwakom na ekranie tekstury, dźwięki i styl
  etykiet z jednego przycisku-szablonu.
sourceBlobSha: dcecf1f4b8ed8fd276d04cbd060f308c22ea655e
---

# Szablony przycisków i suwaków

Szablon to [element Przycisk](/elements#button), który przekazuje swój wygląd wszystkim pozostałym przyciskom lub suwakom na ekranie — zarówno domyślnym, jak i własnym. Zmień szablon, a wszystkie te elementy zmienią się razem z nim.

> [!TIP]
> Aby uzyskać taki sam wygląd we wszystkich menu gry, użyj funkcji [Globalne dostosowania](/global-customizations). Szablony dotyczą jednego ekranu albo wszystkich ekranów wczytywanych przez [uniwersalny układ](/universal-layouts).

# Tworzenie szablonu

1. Dodaj element Przycisk do układu.
2. Kliknij go prawym przyciskiem myszy, otwórz **Ustawienia szablonu** i włącz **Tryb szablonu**.
3. Ustaw opcję **Udostępniaj ustawienia dla** na **Przyciski** lub **Suwaki**.
4. Ustaw tekstury, dźwięki i etykiety szablonu tak, jak chcesz — podobnie jak w przypadku każdego innego przycisku. Jeśli wybierzesz **Suwaki**, ustawienia tekstur będą dotyczyć tekstur suwaków.

Szablon nie jest widoczny poza edytorem, więc umieść go w dowolnym miejscu, w którym nie będzie przeszkadzał. W edytorze szablon suwaków wygląda jak suwak.

# Co udostępniają szablony

## Zawsze

- Tekstury przycisku (lub suwaka) wraz z ustawieniami [dziewięcioczęściowego skalowania](/nine-slicing-and-tiling).
- Dźwięki najechania, opuszczenia i kliknięcia.

Gdy szablon jest aktywny, przyciski używają jego tekstur i dźwięków zamiast własnych. Jeśli szablon nie ma tekstur, przyciski również nie używają własnych tekstur.

## Po włączeniu

Włącz poniższe opcje w **Ustawieniach szablonu**:

| Ustawienie | Co przyciski pobierają z szablonu |
|---|---|
| **Udostępniaj etykietę w trybie szablonu** | **Etykietę** i **Etykietę po najechaniu**, a także cały styl etykiety: **Wyrównanie etykiety**, **Skala etykiety**, **Kolor podstawowy etykiety**, **Kolor etykiety po najechaniu**, **Cień etykiety** oraz **Podkreślaj etykietę po najechaniu**. |
| **Udostępniaj pozycję X w trybie szablonu** i **Udostępniaj pozycję Y w trybie szablonu** | Pozycję. Domyślne przyciski przesuną się tylko wtedy, gdy ich **Punkt zakotwiczenia** będzie inny niż **Domyślny (oryginalny)**. |
| **Udostępniaj krycie w trybie szablonu** | Krycie. |
| **Udostępniaj widoczność w trybie szablonu** | Widoczność. Przyciski będą pokazywane i ukrywane razem z szablonem, a ich własne ustawienia widoczności, takie jak **Wymagania wczytywania**, nie będą uwzględniane. Informacja o prawach autorskich na ekranie tytułowym pozostaje zawsze widoczna. |

## Wyrównanie etykiet wszystkich przycisków

Po włączeniu opcji **Udostępniaj etykietę w trybie szablonu** wszystkie przyciski przejmują również tekst z szablonu, dlatego ta opcja jest przeznaczona do ekranów, na których wszystkie przyciski mają mieć ten sam tekst.

Aby wyrównać same etykiety, zachowując ich tekst:

- Na jednym ekranie zaznacz przyciski, klikając je z wciśniętym klawiszem `Ctrl` (zobacz [Zaznaczanie](/layout-editor#selecting)), kliknij jeden z nich prawym przyciskiem myszy i ustaw **Wyrównanie etykiety** dla wszystkich.
- We wszystkich menu użyj opcji **Wyrównanie etykiety** w sekcji [Globalne dostosowania](/global-customizations#labels).

# Warto wiedzieć

- Szablonem może być tylko element Przycisk, ale działa on zarówno z domyślnymi, jak i własnymi przyciskami oraz suwakami.
- Ekran może jednocześnie mieć jeden szablon przycisków i jeden szablon suwaków. Jeśli dla tego samego rodzaju elementów istnieje więcej szablonów, działa tylko jeden z nich.
- Szablon działa tylko wtedy, gdy jest widoczny. Dodając do niego [wymagania](/element-visibility), możesz go włączać i wyłączać.
- Szablon z włączoną opcją **Udostępniaj widoczność w trybie szablonu** działa również wtedy, gdy jest ukryty, więc przyciski ukrywają się razem z nim. Dodając wymagania do takiego szablonu, możesz jednocześnie ukryć wszystkie przyciski na ekranie.
