# Analyse des accidents aériens (Phase 1 Project)

## Objectif
Notre entreprise souhaite entrer dans le secteur aéronautique.  
But : identifier les avions et conditions de vol présentant le moins de risques afin de guider les investissements.

## Données
- Source : [NTSB Aviation Accident Database](https://www.kaggle.com/datasets/khsamaha/aviation-accident-database-synopses)  
- Période : 1962–2023  
- Variables clés : `Make`, `Total Fatal Injuries`, `Broad phase of flight`, `Event Date`

## Analyses principales
1. **Top 10 fabricants par nombre d’accidents**
   ![Graphique fabricants](images)

2. **Taux de fatalité par fabricant (≥ 5 accidents, meilleurs vs pires)**
   ![Graphique taux fatalité](images)

3. **Répartition des accidents par phase de vol**
   ![Graphique phases de vol](images)

## Conclusions & Recommandations
- Certains fabricants présentent un **taux de fatalité plus faible**, donc moins risqués.  
- La majorité des accidents surviennent lors des **phases critiques** (décollage/atterrissage).  
- Les tendances temporelles suggèrent que la sécurité s’améliore avec les modèles récents.  

### Recommandations
1. Favoriser les fabricants à faible taux de fatalité.  
2. Renforcer la formation des pilotes sur les phases critiques.  
3. Surveiller les tendances temporelles pour cibler les modèles récents.  

## Contenu du repo
- `aviation_project_notebook.ipynb` → analyses techniques.  
- `presentation.pdf` → présentation non-technique.  
- `aviation_cleaned.csv` → dataset nettoyé.  
- `dashboard.pbix` → dashboard Power BI.  

## Auteur
Christie Féliza Maguelonne ANILUS/ aniluschristie@gmail.com
