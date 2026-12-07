<!-- toulouse-demain:graph-report -->
## Rapport de construction du graphe : SUCCÈS AVEC AVERTISSEMENTS

- Date : 2026-12-07 13:22 UTC
- Événement : `schedule`, branche `main`, commit `e962114`
- Image OTP : `docker.io/opentripplanner/opentripplanner:2.10.0`
- Exécution : https://github.com/CyprienBethe/toulouse-demain/actions/runs/47828224266
- Durée depuis le début du workflow : 8 min 45 s

### Étapes

| Étape | Résultat |
| --- | --- |
| Téléchargement des sources | réussi |
| Calcul de la zone | réussi |
| Découpage OpenStreetMap | réussi |
| Filtrage du GTFS SNCF | réussi |
| Construction du GTFS futur (data engineer) | réussi |
| Construction du graphe OTP | réussi |
| Démarrage du serveur OTP | réussi |
| Trajets de référence | réussi |

### Données

| Source | Taille | SHA-256 (début) | Last-Modified |
| --- | --- | --- | --- |
| tisseo | 13,02 Mo | `01ac95f1983b` | ? |
| sncf | 6,00 Mo | `b8b71ac5ee52` | Sun, 06 Dec 2026 20:44:46 GMT |
| osm | 365,71 Mo | `e8aca8808c37` | Mon, 07 Dec 2026 00:21:59 GMT |

Zone (rectangle WGS84 min_lon,min_lat,max_lon,max_lat) : `1.02706,43.30141,1.81453,43.83973` — calculée sur 5762 arrêts Tisséo + 10.0 km de marge.
OpenStreetMap découpé : 365,71 Mo → 82,94 Mo (osmium version 1.16.0).
GTFS SNCF filtré : 1339 courses, 25 lignes, 125 arrêts gardés ; stop_times 538323 → 6837 lignes ; route_type {'2': 21, '3': 4}.
GTFS futur : 2,32 Mo, 2 lignes (C, B), 105 arrêts, 11130 courses.

### Moteur OpenTripPlanner (mesures de cette exécution)

| Mesure | Valeur |
| --- | --- |
| Durée de construction du graphe | 2 min 35 s |
| Mémoire max du conteneur pendant la construction (-Xmx12g) | 4,17 Go |
| Tas Java vivant max après GC, construction | 1,34 Go |
| Taille de graph.obj | 86,73 Mo |
| Démarrage du serveur (chargement du graphe) | 11 s |
| Mémoire du conteneur serveur prêt (-Xmx6g) | 1,08 Go |
| Mémoire du conteneur serveur après les trajets | 1,18 Go |
| Tas Java vivant max après GC, serveur | 369,10 Mo |

### Trajets de référence (départ 2026-12-08T08:30:00+01:00)

| Trajet | Actuel | 2028 | Écart |
| --- | --- | --- | --- |
| Capitole → Aéroport Toulouse-Blagnac | 28 min | 28 min | identique |
| Gare Matabiau → Ramonville | 20 min | 21 min | 1 min plus long en 2028 |
| Colomiers gare → Labège | 45 min | 45 min | identique |
| Gare de Colomiers → Diagora (Labège) | 53 min | 38 min | 15 min plus court en 2028 |
| Capitole → Gare Matabiau, marche seule | 17 min | — |  |
| Capitole → Aéroport Toulouse-Blagnac, vélo | 38 min | — |  |

- Scénario actuel : 1 agence(s) exclue(s), lignes exclues : aucune
- Scénario 2028 : 0 agence(s) exclue(s), lignes exclues : tisseo:line:69
- Modes présents dans le graphe : BUS, GONDOLA, RAIL, SUBWAY, TRAM ; modes demandés : BUS, TRAM, SUBWAY, RAIL, GONDOLA

<details><summary>Détail des trajets</summary>

**Capitole → Aéroport Toulouse-Blagnac** (transit)
- Départ : Capitole [tisseo, 3 arrêt(s), 43.604465, 1.445537]
- Arrivée : Aéroport [tisseo, 4 arrêt(s), 43.631247, 1.374752]
- actuel : 37 min, 0 corresp., walk 8 min → BUS AERO (tisseo) → walk 0 min
- actuel : 34 min, 0 corresp., walk 8 min → BUS AERO (tisseo) → walk 0 min
- actuel : 28 min, 0 corresp., walk 8 min → BUS AERO (tisseo) → walk 0 min
  (réponse en 894 ms)
- 2028 : 37 min, 0 corresp., walk 8 min → BUS AERO (tisseo) → walk 0 min
- 2028 : 34 min, 0 corresp., walk 8 min → BUS AERO (tisseo) → walk 0 min
- 2028 : 28 min, 0 corresp., walk 8 min → BUS AERO (tisseo) → walk 0 min
  (réponse en 313 ms)

**Gare Matabiau → Ramonville** (transit)
- Départ : Toulouse Matabiau [sncf, 4 arrêt(s), 43.611206, 1.453616]
- Arrivée : Ramonville [tisseo, 12 arrêt(s), 43.555864, 1.477048]
- actuel : 20 min, 1 corresp., RAIL K5 (sncf) → walk 4 min → SUBWAY B (tisseo) → walk 1 min
- actuel : 32 min, 0 corresp., walk 14 min → SUBWAY B (tisseo) → walk 1 min
- actuel : 30 min, 1 corresp., walk 6 min → SUBWAY A (tisseo) → walk 2 min → SUBWAY B (tisseo) → walk 1 min
  (réponse en 371 ms)
- 2028 : 21 min, 1 corresp., RAIL K5 (sncf) → walk 4 min → SUBWAY B (futur) → walk 3 min
- 2028 : 32 min, 0 corresp., walk 13 min → SUBWAY B (futur) → walk 3 min
- 2028 : 32 min, 0 corresp., walk 13 min → SUBWAY B (futur) → walk 3 min
  (réponse en 270 ms)

**Colomiers gare → Labège** (transit)
- Départ : Colomiers [sncf, 3 arrêt(s), 43.603734, 1.334221]
- Arrivée : Labège Innopole [sncf, 3 arrêt(s), 43.547467, 1.512964]
- actuel : 45 min, 1 corresp., RAIL C6 (sncf) → RAIL K3 (sncf)
- actuel : 57 min, 2 corresp., RAIL C6 (sncf) → walk 4 min → SUBWAY B (tisseo) → walk 4 min → BUS 80 (tisseo) → walk 3 min
- actuel : 68 min, 1 corresp., RAIL C6 (sncf) → RAIL C3 (sncf)
  (réponse en 433 ms)
- 2028 : 48 min, 0 corresp., walk 4 min → SUBWAY C (futur) → walk 10 min
- 2028 : 48 min, 0 corresp., walk 4 min → SUBWAY C (futur) → walk 10 min
- 2028 : 45 min, 1 corresp., RAIL C6 (sncf) → RAIL K3 (sncf)
  (réponse en 276 ms)

**Gare de Colomiers → Diagora (Labège)** (transit)
- Départ : Colomiers [sncf, 3 arrêt(s), 43.603734, 1.334221]
- Arrivée : Diagora [futur, 2 arrêt(s), 43.544148, 1.50968]
- actuel : 53 min, 1 corresp., RAIL C6 (sncf) → RAIL K3 (sncf) → walk 8 min
- actuel : 68 min, 3 corresp., RAIL C16 (sncf) → walk 4 min → BUS 34 (tisseo) → walk 3 min → SUBWAY B (tisseo) → walk 2 min → BUS 79 (tisseo) → walk 2 min
- actuel : 61 min, 2 corresp., RAIL C6 (sncf) → walk 4 min → SUBWAY B (tisseo) → walk 2 min → BUS 79 (tisseo) → walk 2 min
  (réponse en 326 ms)
- 2028 : 38 min, 0 corresp., walk 4 min → SUBWAY C (futur)
- 2028 : 38 min, 0 corresp., walk 4 min → SUBWAY C (futur)
- 2028 : 38 min, 0 corresp., walk 4 min → SUBWAY C (futur)
  (réponse en 240 ms)

**Capitole → Gare Matabiau, marche seule** (walk)
- Départ : Capitole [tisseo, 3 arrêt(s), 43.604465, 1.445537]
- Arrivée : Toulouse Matabiau [sncf, 4 arrêt(s), 43.611206, 1.453616]
- actuel : 17 min, 0 corresp., walk 17 min
  (réponse en 22 ms)

**Capitole → Aéroport Toulouse-Blagnac, vélo** (bicycle)
- Départ : Capitole [tisseo, 3 arrêt(s), 43.604465, 1.445537]
- Arrivée : Aéroport [tisseo, 4 arrêt(s), 43.631247, 1.374752]
- actuel : 38 min, 0 corresp., bicycle 38 min
  (réponse en 114 ms)

</details>

### Avertissements

- colomiers-labege / 2028 : le trajet le plus rapide n'emprunte pas la ligne C (futur)

- Graphe publié : release « graph-20261207-19 »
