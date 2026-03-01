# 🏠 Bordeaux Real Estate : Pipeline de Données de A à Z

Ce projet présente un pipeline complet d'acquisition, de traitement et de visualisation des données du marché immobilier (maisons) dans un rayon de 10km autour de Bordeaux.

##  Points Forts du Projet
- **Web Scraping Avancé** : Extraction automatisée via un scraper hybride (`Requests` pour la rapidité et `Selenium` pour le contenu dynamique/JSON-LD).
- **Data Engineering** : Nettoyage rigoureux des données, gestion des outliers (méthode IQR) et géolocalisation des biens via l'API Nominatim.
- **Analyse Géospatiale** : Intégration de données cartographiques (GeoJSON) pour une analyse à l'échelle du quartier (IRIS).
- **Dashboard Interactif** : Application web développée avec `Streamlit` intégrant des cartes choroplèthes et des graphiques `Plotly`.

##  Architecture du Projet
- `DATA/` : Jeux de données bruts et nettoyés, incluant le fichier GeoJSON.
- `SRC/` : Scripts Python modulaires (`SCRAPER.py`, `CLEAN_DATA.py`, `ANALYSE.py`).
- `NOTEBOOKS/` : Analyse exploratoire (EDA) détaillée.
- `dashboard.py` : Interface utilisateur pour la visualisation des résultats.



##  Résultats & Insights
- **Accuracy du modèle** : Analyse basée sur un dataset propre de haute qualité.
- **Effet DPE** : Mise en évidence de la "valeur verte" et de la décote des passoires thermiques sur le marché bordelais.
- **Gradient de prix** : Visualisation claire de la baisse des prix au m² à mesure que l'on s'éloigne du centre-ville.

##  Installation
1. Cloner le dépôt :
   ```bash
   git clone [https://github.com/Jayy0821/Bordeaux-Real-Estate-Analysis.git](https://github.com/Jayy0821/Bordeaux-Real-Estate-Analysis.git)
