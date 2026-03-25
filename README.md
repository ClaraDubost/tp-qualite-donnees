# Qualité de données — Analyse éCO2mix (Mai–Août 2019)

Analyse de la qualité des données régionales de consommation et production électrique française avec Talend Open Studio for Data Quality, sur la période mai–août 2019 (70 848 enregistrements, 12 régions).

## Rapport complet

-> [Voir le rapport en ligne](https://claradubost.github.io/tp-qualite-donnees/Compte_rendu.pdf)

## Analyses réalisées

- **Analyse structurelle** — vue d'ensemble de la base PostgreSQL
- **Analyses de colonnes (33 colonnes)** — complétude, valeurs distinctes, résumé statistique, modèles regex
- **Anomalies détectées** — valeurs négatives sur les colonnes de production (thermique, nucléaire, éolien, solaire), colonnes entièrement vides (TCO/TCH, batterie, éolien offshore)
- **Règles métier (5 règles)** — validation des contraintes de domaine
- **Dépendance fonctionnelle** — `Code_INSEE_region → Region` (100% respectée)
- **Analyse de redondance** — croisement avec le référentiel officiel des régions (data.gouv.fr) : 100% de correspondance
- **Analyse SQL** — corrélation population / consommation par région

## Jeu de données

[éCO2mix régional consolidé — Portail ODRÉ](https://opendata.reseaux-energies.fr/explore/dataset/eco2mix-regional-cons-def/)

## Auteures

Clara DUBOST & Sirine DAKHLI — IDIA5, Polytech Nantes — Décembre 2025
