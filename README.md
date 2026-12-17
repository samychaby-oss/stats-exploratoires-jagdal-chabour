# Analyse exploratoire — Films et test de Bechdel

**Équipe :** Mohamed Jagdal, Samy Chabour · Statistiques exploratoires · 16–17 décembre 2026

**Jeu de données :** `bechdel` ([fiche](catalogue/bechdel/FICHE.md))

## Question

Dans l'échantillon de films étudié (n = 1 794), comment le résultat au test de Bechdel est-il associé à l'année de sortie, au budget et aux recettes ?

Questions de départ :
1. Quelle proportion de films réussit le test de Bechdel (`PASS`), et quel est le motif principal d'échec ?
2. Cette proportion varie-t-elle selon la décennie de sortie ?
3. Les budgets (`budget_usd_2013`) et les recettes (`recettes_monde_usd_2013`) diffèrent-ils selon le résultat au test, et la période de sortie joue-t-elle un rôle de variable confondante ?

## Jeu de données

- **Source :** FiveThirtyEight, dossier `bechdel` (*The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, Walt Hickey, 2014), à partir de BechdelTest.com (site collaboratif rempli par des volontaires) et The-Numbers.com.
- **Licence :** Creative Commons Attribution 4.0 International (CC BY 4.0).
- **Fichier :** `catalogue/bechdel/donnees.csv` (version du catalogue du cours, 8 colonnes).
- **Une ligne =** un film sorti entre 1970 et 2013 (identifiant `imdb`). **1 794 films** avant et après la préparation (aucun doublon, aucun film retiré).
- **Variables principales :** année de sortie (`annee`), résultat binaire (`test_reussi`, recodé `bechdel` = PASS / FAIL), résultat détaillé (`resultat_test`), budget (`budget_usd_2013`) et recettes aux États-Unis et dans le monde (`recettes_usa_usd_2013`, `recettes_monde_usd_2013`), en dollars constants de 2013.

## Reproduire l'analyse

Python 3.10+ recommandé.

```bash
git clone https://github.com/jagdal/stats-exploratoires-jagdal-chabour.git
cd stats-exploratoires-jagdal-chabour
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*. Le notebook lit `catalogue/bechdel/donnees.csv` par un chemin relatif ; aucune connexion Internet n'est nécessaire.

## Résultats clés

- **Proportion de réussite au test de Bechdel (`PASS`) :** Sur les 1 794 films de l'échantillon (1970–2013), **44,8 % (803 films)** réussissent le test (`PASS`) contre **55,2 % (991 films)** qui échouent (`FAIL`), principalement parce que les personnages féminins ne se parlent pas (« ne se parlent pas » : 28,7 %, 514 films).
- **Différence de budgets selon le résultat au test :** Les films `PASS` disposent d'un budget ajusté significativement plus faible que les films `FAIL` — médiane de **31,5 M\$** (moyenne 46,3 M\$, n = 803) contre **44,0 M\$** (moyenne 62,9 M\$, n = 991), soit un écart moyen de **-16,6 M\$** (test t de Welch : t = -6,58, p = 6,2 × 10⁻¹¹, d de Cohen = -0,31, confirmé par 10 000 permutations avec p < 0,0001).
- **Association entre décennie et résultat au test :** La proportion de films `PASS` varie significativement selon la décennie (χ² = 26,06, ddl = 4, p = 3,1 × 10⁻⁵, V de Cramér = 0,121), passant de **25,9 %** (14 / 54) dans les années 1970 et **28,8 %** (36 / 125) dans les années 1980 à **48,7 %** (409 / 840) dans les années 2000 et **45,0 %** (197 / 438) dans les années 2010.

![Part de films PASS par décennie](figures/pass_par_decennie.png)

*Lecture : la part de films qui réussissent le test passe de 25,9 % dans les années 1970 à 48,7 % dans les années 2000, puis 45,0 % sur 2010–2013 (n = 1 794).*

## Limites

- **Biais de sélection :** L'échantillon (1 794 films) est centré sur le cinéma commercial anglophone et les productions récentes (71,2 % des films sont sortis dans les années 2000 et 2010) ; les conclusions ne peuvent donc pas être généralisées à toute la production cinématographique mondiale.
- **Mesure partielle de la représentation :** Le test de Bechdel vérifie uniquement un critère minimal (deux femmes nommées qui se parlent d'autre chose que d'un homme) et ne mesure ni le temps d'écran ni la qualité des rôles féminins.
- **Variables confondantes absentes :** Le genre du film (action, super-héros, comédie, drame), le pays, le budget marketing ou le sexe de la réalisation ne figurent pas dans les données et peuvent influencer simultanément les budgets et la réussite au test.
- **Absence de causalité :** Les associations statistiques observées ne prouvent pas qu'un budget élevé empêche de réussir le test de Bechdel, ni inversement.
- **Données financières :** Quelques valeurs manquantes (11 sur `recettes_monde_usd_2013`, 18 sur `recettes_usa_usd_2013`) et une forte asymétrie due aux blockbusters imposent l'usage de statistiques robustes (médiane, IQR, corrélation de Spearman).

## Répartition du travail

- **Mohamed Jagdal :** Création du dépôt GitHub (`stats-exploratoires-jagdal-chabour`), remplissage du formulaire de choix de jeu, Partie 0 (présentation des données, source/licence, dictionnaire des variables et questions de départ), Partie 1 (préparation, conversion des types, gestion des doublons, valeurs manquantes et valeurs nulles) et Partie 3 (analyse des variables qualitatives et traitement des modalités rares).
- **Samy Chabour :** Partie 2 (analyse des variables quantitatives, indicateurs de position/dispersion, histogrammes, boxplots et Q-Q plot), Partie 4 (croisements des trois types et discussion de la variable confondante), Partie 5 (tests statistiques de Welch et du χ² avec taille d'effet + test par permutation), Partie 6 (conclusion chiffrée et limites) et relecture finale du `README.md`.

## Usage de l'IA

Un assistant IA (Gemini) a été utilisé pour structurer le notebook et corriger la syntaxe Python des graphiques et des tests. Claude a été utilisé pour vérifier la conformité du rendu aux consignes, adapter les noms de variables au fichier du catalogue et signaler une erreur de chiffres dans la partie 4, que nous avons corrigée. Claude avait aussi reformulé certains paragraphes des parties 1, 3 et 4 : nous les avons réécrits nous-mêmes. Toutes les interprétations finales sont les nôtres

## Sources

- Données : FiveThirtyEight. *The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, données `bechdel/movies.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : aucun ; les exemples de code du modèle de notebook du cours ont été adaptés.
