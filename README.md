# NXP Météo

Comparaison des prévisions météo (20 modèles) et radar en direct pour des endroits du Québec : précipitations hivernales, neige, pluie, verglas, températures, vent.

Ouvrir `index.html` dans un navigateur, ou via GitHub Pages.

Données : Open-Meteo (modèles), Environnement Canada GeoMet (radar), fond de carte et satellite © Esri.

## Pondération des modèles

La moyenne affichée est pondérée par la fiabilité connue de chaque modèle (poids différents pour les jours 1-2 et 3+, voir `W` dans index.html).
Les modèles « combinés » (seamless) ont un poids réduit, car ils reprennent les mêmes données que leurs versions séparées.

Sources principales :
- ECMWF, performance des prévisions 2025 : https://www.ecmwf.int/en/newsletter/187/news/forecast-performance-2025
- EGU 2026, comparaison ICON / IFS / GEFS / AIFS : https://meetingorganizer.copernicus.org/EGU26/EGU26-7617.html
- Vérification multi-centres de l'OMM : https://wmolcdnv.ecmwf.int

Les poids sont une estimation raisonnée, pas une mesure faite pour Charlevoix.
