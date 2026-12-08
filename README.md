# A.R.N.I — Obudowa i mechanika (CAD / STL) — Wersja Alpha

Autorskie pliki do druku 3D dla robota **A.R.N.I** oraz kontrolera, przygotowane w ramach prac **Koła Naukowego Informatyki Współczesnej Collegium Witelona**.
> [!TIP]
> **Pełna dokumentacja projektu (schematy, instrukcja uruchomienia, BOM):** [Otwórz A.R.N.I Wiki (GitHub Pages)](https://kolo-naukowe-informatyki-wspolczesnej.github.io/A.R.N.I-Wiki/)

> [!WARNING]
> **Wersja Alpha (WIP):** Modele są we wczesnej fazie testowej — wymiary, tolerancje i mocowania mogą ulec zmianie w kolejnych rewizjach.

---

## Autorskie pliki modeli 3D (`stl/`)

| Plik | Element | Przeznaczenie |
| :--- | :--- | :--- |
| [`body.stl`](stl/body.stl) | **Tułów robota** | Główna obudowa mieszcząca podwozie, silniki TT, mostek L298N, ESP32, przetwornicę MP1584EN, czytnik SD oraz wzmacniacz z głośnikiem |
| [`head.stl`](stl/head.stl) | **Głowa robota** | Ruchomy element montowany na osi serwomechanizmu **SG90** |
| [`controller.stl`](stl/controller.stl) | **Obudowa kontrolera** | Obudowa mieszcząca ESP32-C3 SuperMini, gałkę analogową, baterię 9 V oraz przetwornicę Mini360 |

---

## Gotowe modele z sieci (zewnętrzne źródła)

Oprócz autorskich części w projekcie wykorzystano również cztery gotowe modele pobrane z internetu:

| Element | Model i autor (źródło) | Licencja | Zastosowanie w robocie |
| :--- | :--- | :--- | :--- |
| **Uchwyt silników TT** | [TT motor holder Version 2](https://www.thingiverse.com/thing:7332837) — autor: *Arngineering* | CC BY-NC-SA 4.0 | Mocowanie silników napędowych TT do podwozia |
| **Przedłużenie wału silników TT** | [BO motor shaft extender](https://www.printables.com/model/1249933-bo-motor-shaft-extender/related) — autor: *devvrat arya* | CC BY-NC-SA 4.0 | Przedłużenie wału silników TT |
| **Dźwignia sterowa (Control Horn)** | [Small control horn for RC planes](https://www.printables.com/model/227996-small-control-horn-for-rc-planes/files) — autor: *c-arts-modelle* | CC BY-NC-SA 4.0 | Połączenie serwa SG90 (przez popychacz ze spinacza) z głową robota |
| **Ramka dla L298N** | [L298n basic mount](https://www.thingiverse.com/thing:6121113) — autor: *dudufreeride* | CC BY-NC-SA 4.0 | Ramka mocująca L298N, zapewniająca dystans między gorącym mostkiem H a obudową |
