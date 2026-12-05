# Pilotage de la performance commerciale B2B – Énergie routière

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-1C2E79)
![Power Query](https://img.shields.io/badge/Power%20Query-217346)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

## Description

Ce tableau de bord Power BI sert à piloter l'activité commerciale d'un réseau d'énergie routière. Le réseau vend à des transporteurs français :
- des énergies traditionnelles : gazole et AdBlue ;
- des nouvelles énergies : HVO100, bioGNV et recharge électrique.

Il réunit sur une seule page le chiffre d'affaires, la marge, l'atteinte des objectifs par commercial, l'évolution des segments de clients et la transition vers les nouvelles énergies.

> **Données simulées.** Les données commerciales réelles étant confidentielles, le jeu de données a été généré en Python. Il reproduit des comportements réalistes : saisonnalité, perte et gain de clients, objectifs commerciaux et montée des nouvelles énergies.

## Objectifs

Le tableau de bord répond aux questions que se pose une direction commerciale :

- **Croissance** : le chiffre d'affaires et la marge progressent-ils par rapport à l'année précédente ?
- **Performance** : quels commerciaux atteignent leurs objectifs ?
- **Segments** : quels types de clients portent la croissance, et lesquels reculent ?
- **Risque** : quels clients voient leur chiffre d'affaires baisser de plus de 30 % sur un an ?
- **Transition énergétique** : à quel rythme progresse la part des nouvelles énergies ?

## Aperçu du tableau de bord

![Tableau de bord](images/dashboard.png)

## Résultats clés (2025 vs 2024)

| Indicateur | Valeur |
|---|---|
| Chiffre d'affaires | **18,2 M€** (+4,3 %) |
| Taux de marge brute | **5,1 %** (+0,1 pt) |
| Atteinte des objectifs | **95 %** (objectif de 19,1 M€) |
| Clients actifs | **318** (+28) |
| Part des nouvelles énergies | **6,2 %** (+2,2 pts) |

**Enseignements :**
- **Une croissance réelle mais en dessous de l'objectif** : seuls 2 commerciaux sur 6 dépassent leur objectif annuel.
- **Les grands comptes progressent (+12,2 %) alors que les PME reculent (−1,5 %).** Les PME sont le levier prioritaire, avec une offre dédiée ou une campagne de réactivation.
- **Les nouvelles énergies passent de 4 % à plus de 6 % du chiffre d'affaires en deux ans**, tirées par le HVO100.
- **Le creux d'août est saisonnier** et revient chaque année : les objectifs mensuels doivent en tenir compte.

## Architecture

```mermaid
flowchart LR
    A[Fichiers CSV<br/>ventes, clients, produits,<br/>commerciaux, objectifs] --> B[Power Query<br/>import, typage, nettoyage]
    B --> C[Modèle en étoile<br/>+ table Calendrier]
    C --> D[Mesures DAX<br/>N-1, objectifs, alertes]
    D --> E[Tableau de bord<br/>Power BI]
```

### Modèle de données

```mermaid
erDiagram
    Calendrier ||--o{ ventes : "Date"
    clients ||--o{ ventes : id_client
    produits ||--o{ ventes : id_produit
    commerciaux ||--o{ clients : id_commercial
    commerciaux ||--o{ objectifs : id_commercial
    Calendrier ||--o{ objectifs : "mois"
```

| Table | Lignes | Contenu |
|---|---|---|
| `ventes` | 91 846 | Transactions : date, client, produit, quantité, chiffre d'affaires, marge |
| `clients` | 320 | Segment (taille de flotte), région, commercial, dates de contrat |
| `produits` | 5 | Famille d'énergie, unité, prix, taux de marge |
| `commerciaux` | 6 | Commerciaux et secteurs |
| `objectifs` | 144 | Objectif mensuel de chiffre d'affaires par commercial (2024–2025) |
| `Calendrier` | 731 | Table de dates DAX |

## Mesures DAX

L'ensemble des mesures est disponible dans [`dax/measures.dax`](dax/measures.dax).

```dax
CA HT N-1 = CALCULATE ( [CA HT], SAMEPERIODLASTYEAR ( Calendrier[Date] ) )

Atteinte objectif % = DIVIDE ( [CA HT], [Objectif CA] )

Clients en recul (>30 %) =
COUNTROWS (
    FILTER ( VALUES ( clients[id_client] ),
        VAR ca = [CA HT]  VAR ca1 = [CA HT N-1]
        RETURN ca1 > 0 && DIVIDE ( ca - ca1, ca1 ) < -0.3 ) )
```

Ces mesures reposent sur plusieurs techniques :
- time intelligence ;
- modification du contexte de filtre avec `CALCULATE` ;
- transition de contexte ;
- libellés dynamiques ;
- mise en forme conditionnelle pilotée par des mesures.

## Outils

| Outil | Utilisation |
|---|---|
| **Power BI Desktop** | Modélisation et visualisation |
| **Power Query** | Import, typage et préparation des données |
| **DAX** | Indicateurs, comparaisons sur un an, alertes |
| **Python** (pandas, NumPy) | Génération du jeu de données simulé |

## Structure du dépôt

```
├── dashboard_ventes_energie.pbix   Rapport Power BI
├── data/                           Jeu de données (CSV)
├── dax/measures.dax                Mesures DAX
├── scripts/generate_data.py        Générateur de données
├── images/                         Captures du tableau de bord
└── requirements.txt                Dépendances Python
```

## Utilisation

1. Ouvrir `dashboard_ventes_energie.pbix` avec [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).
2. Si besoin, mettre à jour le chemin des données : **Transformer les données > Paramètres de la source de données**, puis indiquer le dossier `data/`.

## Auteure

**Meriem Arour** – Master II Économétrie et Data Science, Aix-Marseille Université
[LinkedIn](https://www.linkedin.com/in/meriem-arour/) · [GitHub](https://github.com/MeriemDataSc)
