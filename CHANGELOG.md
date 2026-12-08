# Historia zmian: integracja i karty PelletCAN dla Home Assistant

## 0.5.47
- Nowa nazwa i identyfikatory: integracja **PelletCAN** (domena `pelletcan`), karty `pelletcan-classic-card` i `pelletcan-modern-card`. Bez zgodności wstecznej: usuń starą integrację, dodaj nową i popraw dashboardy.
- Parametry, których kocioł nie ma, są w kartach całkowicie ukryte, a ich encje mają stan „niedostępna”.
- Opcja `mirror` w kartach: podgląd tylko poziomu 0, zawsze bez zapisu.
- Czujnik „Kocioł (CAN)” obok czujnika połączenia z modułem.
