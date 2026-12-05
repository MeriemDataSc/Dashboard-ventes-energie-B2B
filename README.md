# Pilotage commercial – Ventes d'énergie B2B (Power BI)

Tableau de bord Power BI de pilotage de la performance commerciale d'un réseau de stations
fictif. Il s'adresse aux transporteurs routiers en France : gazole, AdBlue, HVO100, bio-GNV et recharge électrique.

> **Données entièrement fictives**, générées pour ce projet (2024–2025, 320 clients, ~92 000 transactions).
> Aucune donnée réelle d'entreprise n'est utilisée.

![Aperçu de la page Vue d'ensemble](apercu_dashboard.png)

## Questions métier traitées

1. Le chiffre d'affaires et la marge progressent-ils par rapport à l'année précédente ?
2. Quels commerciaux atteignent leurs objectifs, et lesquels décrochent ?
3. Quels segments de clients tirent la croissance, et lesquels reculent ?
4. Quels clients sont en recul de plus de 30 % (risque de perte) ?
5. À quel rythme progresse la part des nouvelles énergies (HVO, bio-GNV, électrique) ?

## Contenu du dossier

| Fichier | Contenu |
|---|---|
| `data/ventes.csv` | Table de faits : une ligne par transaction (date, client, produit, quantité, CA HT, marge HT) |
| `data/clients.csv` | Clients : segment (taille de flotte), région, commercial, dates de contrat |
| `data/produits.csv` | Produits : famille (traditionnelle / nouvelle énergie), unité, prix, taux de marge |
| `data/commerciaux.csv` | Commerciaux et leur zone |
| `data/objectifs.csv` | Objectif de CA mensuel par commercial |
| `mesures_DAX.txt` | Toutes les mesures DAX, prêtes à copier-coller |
| `apercu_dashboard.png` | Aperçu de la page à reproduire |

Les CSV utilisent le séparateur `;` et la virgule décimale (format français).

---

## Construire le dashboard pas à pas (1 à 2 h)

### Étape 1 – Importer les données (10 min)

1. Ouvrir **Power BI Desktop** (gratuit, Microsoft Store).
2. **Accueil > Obtenir les données > Texte/CSV**, puis choisir `ventes.csv`.
3. Dans la fenêtre d'aperçu, vérifier que le **délimiteur** est *Point-virgule* et cliquer sur **Transformer les données**.
4. Dans Power Query, vérifier les types : `date` = *Date*, `quantite`, `ca_ht`, `marge_ht` = *Nombre décimal*.
   Si les nombres apparaissent comme du texte : clic droit sur la colonne > **Modifier le type > À l'aide des paramètres régionaux** > *Nombre décimal*, *Français (France)*.
5. Répéter pour les 4 autres CSV (`objectifs[mois]` = *Date*), puis **Fermer et appliquer**.

### Étape 2 – Créer le calendrier et le modèle en étoile (15 min)

1. **Modélisation > Nouvelle table**, puis coller le bloc `Calendrier` de `mesures_DAX.txt`.
2. Clic droit sur `Calendrier` > **Marquer comme table de dates** (colonne `Date`).
3. Trier `Calendrier[Mois]` par `Calendrier[N° mois]` (**Outils de colonne > Trier par colonne**).
4. Dans la **vue Modèle**, créer les relations (toutes en *plusieurs-à-un*, filtrage *unique*) :

```
ventes[date]               → Calendrier[Date]
ventes[id_client]          → clients[id_client]
ventes[id_produit]         → produits[id_produit]
clients[id_commercial]     → commerciaux[id_commercial]
objectifs[mois]            → Calendrier[Date]
objectifs[id_commercial]   → commerciaux[id_commercial]
```

### Étape 3 – Ajouter les mesures DAX (15 min)

1. **Accueil > Entrer des données**, nommer la table `_Mesures`, puis **Charger**.
2. Sélectionner `_Mesures` > **Nouvelle mesure**, puis coller chaque mesure de `mesures_DAX.txt`, une par une.
3. Appliquer les formats : euros sans décimale pour les montants, pourcentage à 1 décimale pour les taux.

### Étape 4 – Page 1 « Vue d'ensemble » (30 min)

Reproduire l'aperçu ci-dessus :

| Visuel | Paramètres |
|---|---|
| 5 **cartes** (ou *Carte (nouvelle)*) | `CA HT`, `Taux de marge %`, `Atteinte objectif %`, `Clients actifs`, `Part nouvelles énergies %` – sous-titre : `Évolution CA %` |
| **Graphique en courbes** | Axe X : `Calendrier[Mois]` · Valeurs : `CA HT` et `CA HT N-1` |
| **Barres groupées horizontales** | Axe Y : `commerciaux[commercial]` · Valeurs : `CA HT`, `Objectif CA` (ou une *jauge* par commercial) |
| **Graphique en aires** | Axe X : `Calendrier[Année-Mois]` · Valeur : `Part nouvelles énergies %` |
| **Barres horizontales** | Axe Y : `clients[segment]` · Valeur : `Évolution CA %` – mise en forme conditionnelle : vert si > 0, orange si < 0 |
| **Segments (slicers)** | `Calendrier[Année]` (sélection unique, 2025 par défaut), `clients[region]`, `produits[famille]` |

Astuce de design : fond gris clair `#F6F7F9`, cartes blanches, une seule couleur principale (bleu `#1C2E79`),
vert pour le positif et orange pour le négatif. Le thème se règle dans **Affichage > Thèmes > Personnaliser le thème actuel**.

### Étape 5 – Page 2 « Clients à risque » (20 min, optionnelle)

- **Tableau** : `clients[client]`, `clients[segment]`, `commerciaux[commercial]`, `CA HT`, `CA HT N-1`, `Évolution CA %`,
  filtré sur `Évolution CA %` < −30 % et trié par `CA HT N-1` décroissant.
- **Carte** : `Clients en recul (>30 %)`.
- **Carte choroplèthe ou barres** : `CA HT` par `clients[region]`.

### Étape 6 – Publier le projet (10 min)

1. Enregistrer le fichier sous `dashboard_ventes_energie.pbix` dans ce dossier.
2. Faire une capture d'écran de chaque page (remplacer `apercu_dashboard.png` par votre vraie capture).
3. Créer un dépôt GitHub `dashboard-ventes-energie-b2b`, y déposer tout le dossier (`.pbix` compris).

---

## Ce que montrent les données (à reformuler à l'oral)

- **Croissance de +4,3 % du CA en 2025**, mais **objectif atteint à 95 % seulement** : 4 commerciaux sur 6 sont sous leur objectif.
- **Les grands comptes tirent la croissance (+12 %)**, alors que **les PME reculent (−1,5 %)**. Les PME sont le levier prioritaire, par exemple avec une offre ou une relance dédiée.
- **Les nouvelles énergies passent de 4 % à plus de 6 % du CA en deux ans**, portées surtout par le HVO100 (plus de 70 % de ce CA). La recharge électrique monte en puissance, d'abord chez les grands comptes.
- **Le creux d'août est récurrent** : il faut en tenir compte dans les objectifs mensuels plutôt que de le lire comme une contre-performance.

## Compétences mobilisées

Power BI Desktop · Power Query · modélisation en étoile · DAX (time intelligence, CALCULATE, mesures de ratio) ·
mise en forme conditionnelle · storytelling de la donnée · analyse de performance commerciale.
