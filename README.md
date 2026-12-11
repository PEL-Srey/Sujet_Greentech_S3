# Sujet_Greentech_S3 – Maisons diagnostiquées en DPE en 2025

Rapport Power BI d'analyse des **diagnostics de performance énergétique (DPE) des maisons réalisés en 2025** en France métropolitaine, réalisé pour la société fictive *Greentech Solutions* 

**Auteurs :** Sreynov PELIGAT et Frozan AHMADI

## Objectif

Aider Greentech Solutions à comprendre le parc de maisons diagnostiquées : où sont-elles, comment sont-elles construites et chauffées, combien coûtent-elles en énergie, et comment deux départements se comparent-ils.

## Données

| Élément | Détail |
|---|---|
| Source | Diagnostics de performance énergétique publiés par l'ADEME (https://data.ademe.fr/datasets/dpe02neuf et https://data.ademe.fr/datasets/dpe03existant) |
| Périmètre | Maisons neuves et existantes (logement déjà construite dont le DPE serve à la location, vente ou les travaux) diagnostiquées en 2025, France métropolitaine |
| Volume | 69 320 DPE, 208 colonnes dans le fichier d'origine |
| Mode | Import dans Power BI Desktop |

> Le fichier CSV d'origine est volumineux et n'est pas versionné dans ce dépôt. Pour rafraîchir les données, mettre à jour le chemin de la source dans Power Query (Transformer les données → requête `maison_dpe25` → étape « Source »).

## Contenu du rapport

| Page | Contenu |
|---|---|
| Accueil | Navigation vers les pages d'analyse |
| Vue d'ensemble | Nombre de DPE, âge moyen, maison la plus récente et la plus ancienne, répartition par période de construction, carte des classes DPE par département |
| Caractéristiques des maisons | Qualité de l'isolation, équipements de confort d'été, répartition par surface habitable, énergie de chauffage par période de construction |
| Coût et consommation | Consommation et coût annuels, part de chaque poste de dépense, carte du coût moyen par département |
| Comparateur | Comparaison de deux départements (A et B) : coût moyen, équipements auxiliaires, consommation, répartition du coût par énergie, écart de coût |

Filtres disponibles : **type de parc** (neuf ou existant) et **classe DPE** (A à G).

## Modèle de données

Modèle en étoile autour de la table de faits `maison_dpe25` (un DPE par ligne).

- **Dimensions :** `dim_departement`, `dim_etiquette_dpe`, `dim_type_parc`, `dim_calendrier`
- **Tables dérivées :** `element_isolation` (qualité d'isolation par élément), `conso_energie` (consommation et coût par énergie)
- **Tables sans relation :** `dep_A` et `dep_B` (choix des départements du Comparateur), `dim_droit_acces` (droits d'accès)
- **Volumétrie du modèle :** 10 tables, 6 relations, 39 mesures DAX, 5 colonnes calculées

Le schéma détaillé, les mesures principales et la préparation Power Query sont décrits dans la documentation technique.

## Sécurité (RLS)

Une sécurité au niveau des lignes limite l'accès par **région** selon l'adresse e-mail de la personne connectée.

| Rôle | Effet |
|---|---|
| `Adm` | Accès à toutes les données |
| `acces_libre`, `acces_limiter` | Accès complet si la zone de l'utilisateur est « Toutes », sinon uniquement sa région |

La zone de chaque utilisateur est définie dans la table `dim_droit_acces`. Les rôles se testent dans Power BI Desktop avec *Modélisation → Afficher en tant que*.

## Charte graphique

Police Arial, fond de page `#F5F7F9`, fond des graphiques `#ECEEF0`. Palette principale : turquoise `#72B2BF`, bleu clair `#B7DFE5`, pétrole `#4E7C87`, gris foncé `#555C6A`, avec les accents ambre `#E0A95A`, prune `#8667A6`, corail `#D9775B` et pervenche `#5E7FC0`.

## Contenu du dépôt

> À adapter selon les fichiers réellement déposés.

```
Sujet_Greentech_S3/
├── README.md
├── dpe_maison_25.pbix                     Rapport Power BI
└── docs/
    ├── Documentation_technique_DPE.docx   Modèle, Power Query, DAX, RLS, performances
    └── Documentation_fonctionnelle.pdf    Présentation des pages et des usages
```

## Utilisation du dashboard

1. Accès sur la plateforme Power Bi : https://app.powerbi.com/groups/81e83808-ac9b-4203-8a3a-3db1d802066b/list?experience=power-bi
2. Ouvrir `dpe_maison_25.pbix`.
3. Si Power BI signale une source introuvable, corriger les chemins des sources dans *Transformer les données* (CSV des DPE et fichier Excel des droits d'accès).
4. Rapport publié : https://app.powerbi.com/groups/81e83808-ac9b-4203-8a3a-3db1d802066b/reports/d0ccdb13-7451-46a9-be56-21bfe1d88d2c/7abe996201fad38d1517?experience=power-bi

## Limites connues pour le dashboard

- Hiérarchie région › département › commune et comparaison de deux communes : non réalisées.
- Les sources sont locales : une actualisation automatique dans le service Power BI demanderait une passerelle de données.
- Les tables `dep_A` et `dep_B` n'ont pas de relation : leurs listes affichent tous les départements, mais les mesures du Comparateur ne renvoient que les données autorisées par le RLS.

## Lien divers 

- Vidéo : https://www.youtube.com/watch?v=8t2o5paTZLc
- Maquette : https://www.canva.com/design/DAHdVYVxBgU/EEYNIj7zL0b707ZeIUfgpg/view?utm_content=DAHdVYVxBgU&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h528de308f2
