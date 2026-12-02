# Academy — Analyse des données éducatives EdStats

Ce projet explore les données éducatives de la Banque mondiale pour aider
Academy à présélectionner des marchés pour son offre de formation en ligne.

## Résultats

L’analyse porte sur 2010–2015. Elle retient deux indicateurs : la population
en âge de fréquenter le second cycle du secondaire et le taux brut de
scolarisation dans le supérieur.

Parmi les 137 pays et territoires disposant des deux indicateurs, les cinq
premiers sont les États-Unis, la Corée du Sud, la Turquie, la Russie et
l’Argentine. Ce classement historique sert de point de départ à une étude
de marché.

## Reproduire l’analyse

1. Télécharger l’archive EdStats fournie avec le projet OpenClassrooms.
2. Placer les cinq fichiers `EdStats*.csv` dans un dossier `data/` à côté
   du notebook.
3. Depuis la racine du dépôt, exécuter :

```bash
uv sync --locked
uv run jupyter lab
```

4. Ouvrir `analyse_edstats.ipynb` et exécuter les cellules dans l’ordre.
