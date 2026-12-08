# fotmob-ligas-europa

Scraping semanal de FotMob para 12 ligas: Eredivisie, Pro League (Bélgica), Bundesliga austriaca, Super League suiza,
HNL (Croacia), SuperLiga (Serbia), Super League (Grecia), Süper Lig (Turquía), Championship, 2. Bundesliga,
Ligue 2 y Premiership escocesa.

Por liga, en `data/<liga>/`: `players_latest.csv`, `gk_latest.csv`, `teams_latest.csv` (+ histórico).
En `data/`: `positions.csv` (posición, edad, altura, valor), `lineups.csv`, `player_positions.csv` y `team_formations.csv`.

Orden de los workflows (lunes): scraping 10:00 UTC → posiciones 13:00 → alineaciones 14:00.
La primera vez, lánzalos a mano en ese orden desde Actions.
