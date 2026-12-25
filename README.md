# WK711 Key Changer

Program pro Windows v Delphi, který mění funkce tlačítek klávesnice WK711. Nastavení zapisuje do registru Windows, do klíče `HKEY_LOCAL_MACHINE\SOFTWARE\WayTech\Versato\System`, odkud ho čte ovladač klávesnice.

Repozitář je záloha staršího programu, nahraná v roce 2019.

## Obsah

- `PCT_drv.dpr` – projekt pro Delphi
- `PCT_driver.pas`, `PCT_driver.dfm` – hlavní okno a logika
- `WK711_KC.exe` – sestavený program

Zápis do `HKEY_LOCAL_MACHINE` vyžaduje na novějších Windows práva správce.

## Stav

Projekt se dál nevyvíjí, repozitář slouží jako archiv.
