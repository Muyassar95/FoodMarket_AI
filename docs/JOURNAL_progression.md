# FoodMarket AI — Journal de progression

**Projet :** FoodMarket AI — Data Science, Pricing & Nutrition Intelligence  
**Catégorie pilote :** Céréales du petit-déjeuner  
**Environnement :** Python, Pandas, DuckDB, Plotly, Open Food Facts, Open Prices

---

## J6 — Extension et enrichissement des céréales

**Mise à jour :** 16 novembre 2026  
**Notebook :** `06_extension_echantillon.ipynb`  
**Objectif :** Étendre progressivement l'échantillon d'environ 30 à 70 céréales, en renforçant les classes Nutri-Score sous-représentées.

### 1. Travaux réalisés

- Préparation d'une acquisition ciblée sur les Nutri-Scores A, B, C, D et E.
- Utilisation de l'API Open Food Facts pour récupérer de nouvelles références.
- Mise en place de fonctions Python réutilisables pour l'extraction et le nettoyage.
- Préparation de la fusion des produits du J5 avec les nouvelles acquisitions du J6.
- Identification de plusieurs formats de conditionnement : `311g`, `375 g`, `12 oz (340 g)`, `250g ℮ 8.8 oz`.
- Ajout d'une méthode Pandas avec expression régulière pour extraire les quantités en grammes.
- Préparation de la conversion des grammes en kilogrammes pour les analyses tarifaires.

### 2. Résultats vérifiés

Un extrait de **20 nouvelles références ciblées** a été obtenu.

Répartition observée dans cet extrait :

| Nutri-Score | Nombre |
|---|---:|
| A | 0 |
| B | 6 |
| C | 1 |
| D | 6 |
| E | 7 |
| **Total** | **20** |

Les données présentées contiennent notamment :

- Codes-barres et noms des produits.
- Marques et quantités.
- Nutri-Scores.
- Teneurs en sucres et en fibres.
- Provenance de l'échantillonnage (`CIBLE_J6`).

**Constat :** les observations ciblées renforcent notamment les catégories D et E, mais la classe C reste peu représentée dans cet extrait.

### 3. Contrôles qualité et limites

- Vérifier que chaque référence appartient réellement à la catégorie des céréales du petit-déjeuner.
- Préserver les codes-barres comme chaînes de caractères.
- Éliminer les doublons entre J5 et J6.
- Vérifier les quantités extraites dans les conditionnements complexes.
- Distinguer le poids total du produit et le poids d'une portion.
- Conserver les valeurs nutritionnelles manquantes sans les inventer.
- Documenter le biais lié à la sélection ciblée par Nutri-Score.

**Point de vigilance :** `2 biscuits 38g` permet d'extraire 38 g, mais cette valeur nécessite une vérification avant d'être utilisée comme poids total du produit.

### 4. Preuves et livrables

**Notebook de travail :**
- `notebooks/06_extension_echantillon.ipynb`

**Données à vérifier après export :**
- `data/processed/dim_cereales_j6.parquet`
- `data/processed/j6_echantillonnage.csv`
- `data/processed/fact_prix_cereales_j6.parquet`

**Visualisations prévues :**
- Répartition des Nutri-Scores J5/J6.
- Distribution des sucres selon le Nutri-Score.
- Distribution des fibres selon le Nutri-Score.

### 6. Compétences mobilisées

Python, Pandas, API REST, JSON, expressions régulières, nettoyage de données, gestion des valeurs manquantes, échantillonnage et préparation des analyses statistiques.

---
## J7 — Extension à 100 céréales & Pricing Intelligence concurrentielle

**Date :** 21 novembre 2026  
**Notebook :** `07_pricing_intelligence.ipynb`  
**Statut :** À valider après exécution des contrôles finaux  
**Technologies :** Python, Pandas, DuckDB, SQL, Plotly, Open Food Facts, Open Prices

### 1. Objectifs

- Étendre l'échantillon de **70 à 100 céréales distinctes**, soit 30 nouvelles références.
- Consolider les données nutritionnelles et les quantités normalisées.
- Développer une première analyse concurrentielle des prix au kilogramme.
- Étudier les différences de prix par marque, magasin, période et promotion.
- Appliquer des seuils minimaux pour limiter les interprétations fondées sur des effectifs insuffisants.

### 2. Travaux et traitements prévus

- Acquisition complémentaire de céréales via l'API Open Food Facts.
- Vérification des codes-barres, suppression des doublons et conservation de la provenance des produits.
- Extraction des quantités en grammes et conversion en kilogrammes.
- Identification des conditionnements ambigus nécessitant une vérification.
- Jointure des données produits avec les observations Open Prices à l'aide de DuckDB.
- Calcul des prix normalisés en €/kg lorsque les données le permettent.
- Préparation des statistiques descriptives et des visualisations interactives.

**Ces traitements constituent le programme du J7 ; leur réalisation effective doit être confirmée dans le notebook.**

### 3. Résultats et indicateurs

| Indicateur | Résultat |
|---|---|
| Références initiales J6 | 70 |
| Nouvelles références visées | 30 |
| Total visé J7 | 100 |
| Références uniques obtenues | 100 |
| Produits avec quantité exploitable | 99 |
| Produits avec prix/kg disponible | 99 |
| Magasins identifiés | 15 |
| Marques comparables | 5 |
| Promotions vérifiables | 14 |

### 4. Méthodologie de Pricing Intelligence

Les comparaisons reposent sur les prix observés, normalisés au kilogramme lorsque le poids du produit et la nature du prix sont suffisamment établis.

**Seuils exploratoires retenus :**

| Analyse | Conditions minimales |
|---|---|
| Marques | 10 relevés, 3 produits et 2 magasins |
| Magasins | 10 relevés et 3 produits |
| Périodes mensuelles | 10 relevés, 3 produits et 2 magasins |
| Promotions | 5 observations appariées exploitables, 3 produits et 2 magasins |

Ces seuils sont des règles internes de filtrage, et non des garanties de représentativité statistique.

Les comparaisons entre magasins privilégient les mêmes codes-barres sur des périodes communes. Les analyses temporelles privilégient les couples produit–magasin observés sur des mois consécutifs.

### 5. Contrôles qualité et limites

- Vérifier la correspondance entre codes-barres et produits.
- Conserver les prix et quantités d'origine.
- Signaler les lots et conditionnements ambigus.
- Écarter les prix invalides des indicateurs normalisés.
- Contrôler les devises, dates et lieux d'observation.
- Distinguer les promotions des prix ordinaires.
- Vérifier les effectifs avant toute comparaison.
- Documenter les groupes insuffisamment représentés.

**Limite principale :** les observations Open Prices ne constituent pas un échantillon représentatif de l'ensemble du marché. Les résultats décrivent uniquement les relevés disponibles.

### 6. Difficultés et points de vigilance

- Disponibilité variable des produits via l'API Open Food Facts.
- Risques de doublons lors de l'acquisition complémentaire.
- Conditionnements exprimés dans différents formats.
- Couverture tarifaire potentiellement faible pour certaines céréales.
- Informations de magasin et de promotions parfois incomplètes.
- Risque de comparer des produits ou des périodes non équivalents.

Les comparaisons insuffisamment documentées doivent être signalées plutôt que présentées comme des conclusions concurrentielles.

### 7. Preuves et livrables

**Notebook :**
- `notebooks/07_pricing_intelligence.ipynb`

**Données à vérifier :**
- `data/processed/dim_cereales_j7.parquet`
- `data/processed/fact_prix_cereales_j7.parquet`
- `data/processed/j7_stats_marques.parquet`
- `data/processed/j7_stats_magasins.parquet`
- `data/processed/j7_stats_mois.parquet`
- `data/processed/j7_promotions.parquet`

**Visualisations prévues :**
- Prix médian au kilogramme par marque.
- Comparaison des magasins admissibles.
- Évolution descriptive des prix par mois.
- Analyse des promotions vérifiables.

### 8. Compétences mobilisées

- **Python / Pandas :** extraction, nettoyage et normalisation.
- **SQL / DuckDB :** jointures, agrégations, médianes et fonctions de fenêtrage.
- **Data Quality :** validation, traçabilité et contrôle des valeurs atypiques.
- **Statistiques descriptives :** comparaison d'échantillons et gestion des faibles effectifs.
- **Plotly :** visualisations interactives.
- **Pricing Intelligence :** construction d'indicateurs concurrentiels.

---

## J8 — Développement du dashboard Pricing & Nutrition Intelligence

**Date :** 23 novembre 2026  
**Notebook :** `08_dashboard_pricing.ipynb`  
**Application :** `app_j8.py`  
**Technologies :** Python, Pandas, Plotly, Streamlit, Parquet  
**Statut :** Dashboard fonctionnel — validation des indicateurs à finaliser.

### 1. Objectifs

- Transformer les données préparées au J7 en une application interactive.
- Centraliser les indicateurs de prix et les informations nutritionnelles.
- Développer des filtres par marque, magasin, période, Nutri-Score et promotion.
- Visualiser les comparaisons concurrentielles avec des effectifs minimaux.
- Préparer une application réutilisable pour les futures analyses FoodMarket AI.

### 2. Travaux réalisés

- Chargement des données produits et des observations tarifaires depuis les fichiers Parquet.
- Préparation des variables : prix/kg, dates, mois, marques, magasins et promotions.
- Développement d'une interface interactive avec **Streamlit**.
- Création de KPI : céréales référencées, produits avec prix/kg, relevés exploitables et magasins identifiés.
- Intégration des filtres interactifs dans une barre latérale.
- Programmation des analyses descriptives par marque, magasin et période.
- Intégration d'une analyse des promotions lorsque les prix de référence sont disponibles.
- Ajout d'une section Nutrition Intelligence avec comparaison des sucres et fibres selon le Nutri-Score.
- Mise en place d'un tableau de contrôle qualité et d'un export CSV des observations filtrées.

### 3. Résultats vérifiés

- **Application Streamlit lancée avec succès** dans le navigateur.
- Résolution du problème lié à l'utilisation de `__file__` dans JupyterLab.
- Identification des avertissements `missing ScriptRunContext`, provoqués par l'exécution de Streamlit directement dans un notebook.
- Séparation entre les traitements Jupyter (`.ipynb`) et l'application interactive (`.py`).
- Configuration de l'environnement Python et des bibliothèques nécessaires.


| Indicateur | Résultat |
|---|---|
| Céréales référencées | Oui |
| Produits avec prix/kg exploitable | Oui |
| Relevés de prix disponibles | Oui |
| Magasins identifiés | Oui |
| Marques disposant de relevés | Oui |
| Périodes disponibles | Oui |
| Promotions exploitables | Non |

### 4. Contrôles qualité et limites

- Conservation des prix manquants pour le diagnostic de couverture.
- Exclusion des prix/kg invalides des indicateurs commerciaux.
- Distinction entre prix ordinaires, promotionnels et statuts inconnus.
- Agrégation des observations par produit, magasin et mois.
- Application des seuils minimaux définis au J7 pour les comparaisons.
- Signalement des analyses dont les effectifs sont insuffisants.
- Vérification nécessaire de la cohérence des filtres et des KPI.

**Limite :** le dashboard décrit les observations Open Prices disponibles. Il ne constitue pas une mesure représentative de l'ensemble du marché agroalimentaire.

Les classements de marques et de magasins restent sensibles aux différences de produits et de périodes observés.

### 5. Difficultés et solutions

**Difficulté 1 — Variable `__file__` non définie**

- Cause : exécution du code destiné à un script Python dans JupyterLab.
- Solution : utilisation d'un chemin explicite dans le notebook, puis exécution de l'application dans un fichier `.py`.

**Difficulté 2 — Avertissements Streamlit**

- Erreurs rencontrées : `missing ScriptRunContext` et `Session state does not function`.
- Cause : fonctions Streamlit exécutées sans le serveur d'application local.
- Solution : lancement avec `python -m streamlit run app_j8.py`.

**Difficulté 3 — Organisation du code**

- Problème : coexistence des cellules Jupyter et des fonctionnalités Streamlit dans un même notebook.
- Solution : séparation des traitements analytiques et du code de l'application.

### 6. Preuves et livrables

**Fichiers principaux :**

- `notebooks/08_dashboard_pricing.ipynb`
- `app_j8.py`
- `data/processed/j8_dashboard_data.parquet`
- `requirements.txt`

**Fonctionnalités développées :**

- Dashboard interactif Streamlit.
- Filtres multidimensionnels.
- KPI commerciaux.
- Analyses des prix par marque, magasin et période.
- Analyse des promotions.
- Comparaisons nutritionnelles.
- Contrôles qualité.
- Export CSV.

**Validation restante :** vérifier les valeurs affichées, tester les filtres individuellement et confirmer les fichiers présents dans le dépôt GitHub.

### 7. Compétences acquises

- **Python / Pandas :** préparation, nettoyage, jointures et agrégations.
- **Plotly :** visualisations interactives.
- **Streamlit :** développement d'applications Data Science.
- **Data Engineering :** chargement et exploitation de fichiers Parquet.
- **Business Intelligence :** création de KPI et de filtres.
- **Data Quality :** contrôles de cohérence et gestion des effectifs insuffisants.
- **Environnement Python :** gestion des bibliothèques, scripts et exécution locale.

### 8. Prochaine étape — J9

**Thématique : Comparaisons tarifaires avancées et fiabilisation concurrentielle.**

Travaux prévus :

1. Mesurer la couverture tarifaire réelle du référentiel de céréales.
2. Identifier les mêmes produits observés dans plusieurs magasins.
3. Comparer les prix à code-barres identique et période comparable.
4. Calculer les écarts de prix en euros et en pourcentage.
5. Approfondir les comparaisons concurrentielles par marque.
6. Étudier les variations temporelles à produit et magasin constants.
7. Enrichir progressivement le dashboard Streamlit.
8. Consolider les indicateurs et les contrôles qualité.

### 9. Bilan personnel

Le J8 marque une évolution du projet FoodMarket AI : passage de notebooks d'analyse de données à une **première application interactive de Pricing & Nutrition Intelligence**.

Le développement du dashboard a permis de mieux comprendre la séparation entre les traitements de données, la logique métier et l'interface utilisateur.

**Résultat principal :** application Streamlit opérationnelle.

**Point à améliorer :** renforcer la fiabilité des comparaisons tarifaires, la cohérence des filtres et la validation des indicateurs.

---

## J9 — Pricing Intelligence avancée & comparaisons tarifaires

**Date :** 25 novembre 2026  
**Notebook :** `09_comparaison_prix.ipynb`  
**Application :** `app_j8.py`  
**Technologies :** Python, Pandas, DuckDB, SQL, Plotly, Streamlit  
**Statut :** Analyses réalisées — validation finale des indicateurs à compléter.

### 1. Objectifs

- Fiabiliser les comparaisons tarifaires entre magasins.
- Identifier les mêmes céréales observées dans plusieurs magasins.
- Comparer les prix à code-barres identique et période comparable.
- Calculer les écarts de prix en €/kg et en pourcentage.
- Étudier les variations mensuelles à produit et magasin constants.
- Intégrer les comparaisons admissibles au dashboard Streamlit.

### 2. Travaux réalisés / préparés

- Chargement des données produits et prix issues du J7.
- Préparation des observations tarifaires exploitables.
- Filtrage des prix invalides et des observations promotionnelles pour les comparaisons ordinaires.
- Agrégation des prix médians par produit, magasin et mois.
- Recherche des céréales communes à plusieurs magasins.
- Mise en place de comparaisons appariées avec Pandas et DuckDB.
- Calcul des écarts absolus et relatifs entre magasins.
- Définition de seuils minimaux de comparaison.
- Préparation des analyses descriptives par marque.
- Recherche de variations de prix entre mois consécutifs.

**Validation restante :** confirmer les effectifs et les exports des analyses concurrentielles.

### 3. Résultats vérifiés

**Analyse temporelle :**

La recherche de variations mensuelles a été effectuée en comparant les mêmes produits dans les mêmes magasins sur des mois consécutifs.

**Résultat observé :**

`Pas assez de mois comparables pour construire une courbe.`

Le nombre de périodes respectant les critères minimaux est insuffisant pour produire une visualisation temporelle fiable.

**Interprétation :** cette limite ne signifie pas que les prix sont restés constants, mais que les données disponibles ne permettent pas de mesurer correctement leur évolution.

**Autres indicateurs à compléter :**

| Indicateur | Résultat |
|---|---|
| Céréales référencées | 100 |
| Produits avec prix/kg | 76 |
| Observations tarifaires exploitables | 731 |
| Produits observés dans plusieurs magasins | 44 |
| Comparaisons produit–magasin–mois | 632 |
| Paires de magasins identifiées | 104 |
| Paires respectant les seuils | 1 |
| Mois admissibles pour la courbe temporelle | Moins de 2 |
| Comparaisons par marque admissibles | 1 |

### 4. Méthodologie

**Comparaisons entre magasins :**

- Association des observations selon le code-barres et le mois.
- Calcul du prix médian au kilogramme par produit, magasin et mois.
- Comparaison des mêmes références entre magasins.
- Calcul des écarts de prix en euros et en pourcentage.

**Seuils exploratoires retenus pour les paires de magasins :**

- Au moins 5 comparaisons produit–mois.
- Au moins 3 produits distincts.
- Au moins 2 mois distincts.
- Vérification d'un pays identique pour les magasins comparés.

Ces seuils constituent des critères de filtrage internes et ne garantissent pas la représentativité statistique.

### 5. Contrôles qualité et limites

- Contrôle des codes-barres et identifiants de magasins.
- Vérification des prix au kilogramme positifs.
- Distinction entre promotions et prix ordinaires.
- Détection des observations tarifaires incomplètes.
- Réduction de la surreprésentation des relevés répétés grâce aux médianes.
- Signalement des écarts de prix suspects.
- Contrôle des effectifs avant publication des comparaisons.

**Limite principale :** couverture insuffisante des observations historiques pour mesurer les variations de prix sur plusieurs mois.

Les comparaisons entre magasins restent également dépendantes des produits, périodes et magasins effectivement couverts par Open Prices.

### 6. Difficultés et solutions

**Difficulté — Absence de série temporelle suffisamment documentée**

- **Problème :** nombre insuffisant de mois comparables.
- **Cause possible :** faible répétition des relevés pour les mêmes produits et magasins sur des mois consécutifs.
- **Solution :** conserver les résultats disponibles, ne pas générer de courbe artificielle et documenter cette limite.
- **Perspective :** approfondir la couverture historique et identifier les observations manquantes au J10.

**Enseignement :** l'absence de résultats graphiques exploitables peut constituer un résultat pertinent d'un contrôle de qualité des données.

### 7. Preuves et livrables

**Notebook :**
- `notebooks/09_comparaison_prix.ipynb`

**Fichiers à vérifier après export :**
- `data/processed/j9_prix_mensuels.parquet`
- `data/processed/j9_paires_magasins.parquet`
- `data/processed/j9_stats_paires.parquet`
- `data/processed/j9_comparaisons_valides.parquet`
- `data/processed/j9_stats_marques.parquet`
- `data/processed/j9_variations_mensuelles.parquet`

**Visualisations :**
- Écarts de prix entre magasins : Oui.
- Comparaison des produits identiques : Oui.
- Courbe des variations mensuelles : non produite, faute de périodes admissibles.

**Application Streamlit :** intégration des résultats J9 à confirmer.

### 8. Compétences mobilisées

- **Python / Pandas :** jointures, agrégations, calculs et filtrage.
- **DuckDB / SQL :** identification des références communes et statistiques descriptives.
- **Pricing Intelligence :** comparaisons à produit identique.
- **Analyse temporelle :** comparaison de périodes consécutives.
- **Data Quality :** contrôle de couverture, seuils minimaux et traçabilité.
- **Plotly / Streamlit :** préparation des visualisations et de leur intégration au dashboard.
- **Rigueur analytique :** distinction entre résultats exploitables et données insuffisantes.

---

## J13 — Currency Intelligence & conversion historique en USD

**Date :** 9 décembre 2026  
**Notebook :** `13_conversion_monetaire_usd.ipynb`  
**Technologies :** Python, Pandas, DuckDB, SQL, API REST, JSON, Parquet, Plotly, Streamlit  
**Statut :** Pipeline développé — validation finale à confirmer.

### 1. Objectifs

- Internationaliser les comparaisons tarifaires grâce à une devise commune : le dollar américain (USD).
- Automatiser l'acquisition des taux de change historiques.
- Construire une dimension monétaire réutilisable à grande échelle.
- Préparer la normalisation des prix en USD/kg au J14.
- Limiter les appels API grâce à un système de cache local.

### 2. Travaux réalisés et préparés

**Data Engineering :**

- Exploitation des observations tarifaires internationales du J12.
- Identification des couples devise-date nécessaires.
- Utilisation de l'API Frankfurter v2 pour récupérer les taux historiques.
- Mise en place d'un cache local JSON.
- Nettoyage et transformation des taux de change.
- Construction d'une dimension monétaire avec DuckDB.
- Découpage automatique des périodes de téléchargement par année.

**SQL avancé et Pricing Intelligence :**

- Introduction de la jointure temporelle `ASOF LEFT JOIN`.
- Association de chaque observation au dernier taux historique disponible.
- Conversion des prix originaux en USD.
- Préparation de la conversion des prix de référence hors promotion.
- Conservation des montants et devises d'origine.
- Contrôle de l'ancienneté des taux utilisés.

**Data Visualization et Business Intelligence :**

- Analyse du taux de réussite des conversions par devise.
- Visualisation de l'évolution historique des taux de change.
- Cartographie mondiale de la couverture monétaire.
- Préparation du module Currency Intelligence dans Streamlit.

### 3. Problème technique et correction

**Erreur rencontrée :** HTTP 422 — Unprocessable Entity avec la devise EUR.

**Période concernée :** du 26 février 2019 au 1er novembre 2026.

**Cause probable :** dépassement de la durée maximale autorisée par Frankfurter pour une requête journalière utilisant le paramètre `expand=providers`.

**Correction proposée :**

- Découpage automatique des périodes historiques par année.
- Téléchargement indépendant de chaque période.
- Conservation des réponses dans le cache JSON.
- Gestion des exceptions sans interrompre l'ensemble du pipeline.
- Possibilité de relancer uniquement les téléchargements manquants.

**Bénéfices attendus :** amélioration de la robustesse, de la reproductibilité et de la maintenabilité du pipeline.

La réussite du nouveau téléchargement EUR reste à confirmer.

### 4. Résultats et indicateurs

| Indicateur | Résultat |
|---|---|
| Référentiel global de céréales | Environ 25 000 |
| Nombre de relevés internationaux | 2127 |
| Devises converties | 27 |
| Pays couverts | 42 |
| Relevés convertis en USD | 1808 |
| Relevés non convertis | 1 |
| Taux de réussite des conversions | 99,95% |
| Anomalies de conversion | 1 |

### 5. Contrôles qualité

- Vérification de l'unicité des couples devise-date.
- Contrôle des taux positifs et finis.
- Conservation des observations sans taux disponible.
- Interdiction d'utiliser un taux postérieur à la date du relevé.
- Application d'un seuil maximal de sept jours entre la date du taux et celle du relevé.
- Vérification de la conservation du nombre d'observations après jointure.
- Conservation de la précision numérique des taux.

### 6. Livrables

**Notebook :**

- `notebooks/13_conversion_monetaire_usd.ipynb`

**Tables et indicateurs :**

- `data/processed/dim_taux_change_j13.parquet`
- `data/processed/fact_prix_usd_j13.parquet`
- `data/processed/j13_kpi_fx.parquet`
- `data/processed/j13_stats_taux.parquet`
- `data/processed/j13_stats_devises.parquet`
- `data/processed/j13_stats_statuts.parquet`
- `data/processed/j13_stats_pays.parquet`
- `data/processed/j13_erreurs_fx.parquet`

**Cache, visualisations et application :**

- `data/interim/fx_cache/`
- `reports/figures/j13_*.html`
- `app_j8.py`

La disponibilité effective de ces livrables reste à confirmer après exécution complète.

### 7. Compétences mobilisées

- Python et automatisation des traitements.
- Acquisition de données via API REST.
- Gestion des erreurs HTTP et mise en cache.
- SQL avancé et jointures temporelles.
- Data Engineering et modélisation dimensionnelle.
- Traitement des séries temporelles.
- Normalisation monétaire internationale.
- Big Data Engineering.
- Data Visualization et Business Intelligence.

### 8. Limites méthodologiques

- La couverture historique dépend des devises disponibles auprès des fournisseurs.
- Les conversions en USD ne tiennent pas compte des différences de pouvoir d'achat entre pays.
- Les observations sans taux fiable restent non converties.
- Les prix des produits ne sont pas encore normalisés au kilogramme.
- Les données collaboratives ne garantissent pas une représentativité des marchés nationaux.

---

## J14 — Normalisation internationale des prix alimentaires en USD/kg

**Date :** 19 décembre 2026

### Objectifs

- Standardiser les quantités des produits alimentaires en kilogrammes.
- Exploiter les prix convertis en dollars américains au J13.
- Construire un indicateur de prix comparable entre produits, marques et pays.
- Renforcer la fiabilité des données avant les analyses statistiques et le Machine Learning.

### Travaux réalisés

- Exploitation de la base des céréales issue d'Open Food Facts.
- Utilisation des relevés de prix Open Prices convertis en USD.
- Extraction automatique des quantités avec Python et les expressions régulières (Regex).
- Conversion des grammes, kilogrammes, onces et livres en kilogrammes.
- Traitement des conditionnements multiples.
- Identification des quantités manquantes, ambiguës ou atypiques.
- Jointure des données produits et prix avec SQL et DuckDB.
- Calcul du prix normalisé en USD/kg.
- Détection des prix atypiques par la méthode de l'écart interquartile (IQR).
- Construction d'indicateurs de qualité et de couverture des données.
- Agrégation mensuelle des prix comparables.
- Enrichissement du dashboard interactif Streamlit et Plotly.

### Indicateur principal

Prix normalisé (USD/kg) = Prix converti en USD / Quantité du produit en kg

Cet indicateur permet de comparer des produits présentant différents
conditionnements et différentes devises d'origine.

### Livrables

- `dim_quantites_j14.parquet`
- `fact_prix_normalises_j14.parquet`
- `seuils_prix_j14.parquet`
- `j14_prix_mensuels.parquet`
- `j14_kpi.parquet`
- `j14_stats_pays.parquet`
- `j14_anomalies.parquet`
- `j14_quantites_a_corriger.csv`

### Limites méthodologiques

- Certaines quantités restent manquantes ou difficiles à interpréter.
- Certains pays disposent d'un nombre insuffisant de relevés.
- Les prix atypiques sont signalés et ne sont pas systématiquement supprimés.
- Les données Open Prices ne garantissent pas une représentativité nationale.
- La conversion en USD ne tient pas compte des différences de pouvoir d'achat.
- Les comparaisons internationales nécessitent des produits et des périodes comparables.

### Compétences développées

- Data Engineering et traitement de données volumineuses.
- Nettoyage et standardisation des données.
- Programmation Python réutilisable.
- Manipulation avancée de données avec SQL.
- Statistiques descriptives et détection d'anomalies.
- Pricing Intelligence internationale.
- Data Visualisation.

