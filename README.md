# NXP Météo

Comparaison des prévisions météo (20 modèles) et radar en direct pour des endroits du Québec : précipitations hivernales, neige, pluie, verglas, températures, vent.

Ouvrir `index.html` dans un navigateur, ou via GitHub Pages.

Données : Open-Meteo (modèles), Environnement Canada GeoMet (radar), fond de carte et satellite © Esri.

## Pondération des modèles

La moyenne est pondérée par la précision **mesurée** de chaque modèle : prévisions faites 1 jour et 3 jours d'avance (Open-Meteo, anciennes prévisions) comparées aux précipitations quotidiennes de 5 stations d'Environnement Canada (L'Étape, Forêt Montmorency, Charlevoix (MRC), Mont-Sainte-Anne, Bagotville), du 1er décembre 2025 au 31 mars 2026, environ 600 jours par modèle.

| Modèle | Erreur moyenne 1 j | Erreur moyenne 3 j | Poids j1-2 | Poids j3+ |
|---|---|---|---|---|
| ECMWF AIFS | 1,30 mm | 1,38 mm | 1,3 | 1,6 |
| ECMWF IFS | 1,37 mm | 1,43 mm | 1,2 | 1,5 |
| HRDPS | 1,33 mm | — | 1,3 | — |
| GFS global | 1,30 mm | 1,70 mm | 1,3 | 1,1 |
| NBM | 1,40 mm | 1,78 mm | 1,1 | 1,0 |
| GEM régional | 1,56 mm | — | 0,9 | 0,9 |
| GEM global | 1,58 mm | 2,06 mm | 0,9 | 0,7 |
| HRRR | 1,65 mm | — | 0,8 | — |
| GraphCast | 1,74 mm | 1,82 mm | 0,7 | 0,9 |
| NAM | 1,76 mm | — | 0,7 | — |

Poids = (erreur moyenne de tous les modèles ÷ erreur du modèle)², borné entre 0,3 et 2. Les versions « combinées » (GEM, GFS) ont la moitié du poids mesuré, car elles reprennent les mêmes données.
Limites : un seul hiver; pluviomètres qui sous-estiment souvent la neige; stations proches mais pas exactement aux endroits suivis. La page `fiabilite.html` permet de refaire le calcul.
