# Prompt Log



reel
« trouve moi un sujet pour le travail de groupe en lien avec ma majeure, avec des dataset de qualité et complet disponible et gratuit »
« on voudrait creer un modèle qui prédit la reaction de l'étirement d'une eprouvette (barre avec forme specifique), qui se train sur des test existant avec des eprouvette de materiaux, forme, longueur et autre parametre differents, et qui par la suite prédit comment va se comporter l'etirment d'une eprouvette. Trouve des dataset qui corresponde a notre problème »
« excellent donne moi les liens des datasets que tu recommande »
« https://resslab-hub.epfl.ch/materials/cyclic-coupons Que penses tu de ce dataset ? »
« comment le telecharger »
« voici le dossier clean data dit moi ce que t'en penses »
« fait les objectif de la week 1 du projet pour présenter notre projet avec /style-rendu-td »
« tu as les consigne, je t'ai mit le dossier avec tout les TD de machine learning pour que tu sache ce qu'on a vu. Fait le code du TD dans un jupiter notebook, avec une démarche purement protocolaire, en testant plusieur algo et en choisissant le meilleur de facon rationnelle, sans intuition de ta part. Comment te code dans des sections texte pour qu'on puisse le comprendre. […] Si tu as des questions tu demandes »
« On va changer de sujet et de problématique car notre sujet n'as pas les données dont nous avons besoin. Va sur kaggle ou hugging face, cherche parmi les dataset les plus complets, deduis en une problématique qui peut etre modéliser avec et donne moi celle les plus simple et qui colle le plus a ma majeure »
« est ce que tu valide ce csv pour notre sujet ? »
« fait le travail de la week 2 en respectant le process, tu peux le documenter pour le rapport, tu connais les TD fait au plus simple tout en répondant à la consigne, pas de formule inconnues, d'idée tombée du ciel, applique simplement le protocole. si tu as un doute ou une question tu me demande »
« Est ce que tu peux remplacer ces 2 outils par des outils qu'on a vu en cours dans les TD précedent. Rajoute des section texte pour expliquer et conclure chaque etape, justifier les choix et presenter les resultat »
« on continue fait la week 3 de la meme manière en respectant le process […] »
« fait pareil pour la week 4 »
« regroupe les différentes week en un seul fichier avec tout le process »
« dans le notebook, redige avec /humaniseur et avec la redaction de /style-rendu-td. Fais bien le minimum en justifiant juste ce qu'il faut dans les parties texte, sans abusé pour que ca soit bien crédible. »

embelli

PROMPT 0 - CONTEXTE
Je fais un projet de machine learning en Python (pandas, numpy, matplotlib, scikit-learn uniquement). Dataset : Kaggledata.csv (fatigue des aciers NIMS, Agrawal et al. 2014), 437 lignes. Colonnes : "Sl. No." (numéro de ligne), 25 entrées numériques (composition C, Si, Mn, P, S, Ni, Cr, Cu, Mo ; traitement thermique NT, THT, THt, THQCr, CT, Ct, DT, Dt, QmT, TT, Tt, TCr ; RedRatio, dA, dB, dC) et la cible "Fatigue" en MPa (résistance à la fatigue à 10^7 cycles, flexion rotative). C'est une régression. Écris le code dans un notebook Jupyter, une cellule markdown courte en anglais après chaque cellule de code pour expliquer et commenter le résultat. Reste simple, n'utilise que des outils classiques de scikit-learn, et dis-moi si tu as un doute avant d'avancer. Je te donne les étapes une par une.

PROMPT 1 - AUDIT DES DONNÉES
- charge le csv, affiche shape, head et info
- compte les valeurs manquantes sur tout le tableau
- compte les lignes dupliquées (sans la colonne Sl. No.)
- compte les lignes qui ont exactement les mêmes entrées mais une Fatigue différente
- affiche min / mean / max de chaque colonne
- pour les colonnes de température (NT, THT, CT, DT, QmT, TT), affiche les valeurs sous 100 °C et leur nombre ; vérifie que quand CT = 30 alors Ct = 0, et quand TT = 30 alors Tt = 0
- calcule la somme des éléments chimiques (min et max) pour vérifier que c'est cohérent pour des aciers faiblement alliés
- trace un boxplot par colonne dans une grille
- affiche les 5 plus grandes valeurs de RedRatio ; pour l'acier à RedRatio = 5530, compare sa Fatigue à celle des aciers de la même série (NT = 870, THT = 845, Ni > 1.5, Mo > 0.1), groupés par TT
Conclus pour chaque point si on garde ou si on supprime.

PROMPT 2 - ANALYSE DESCRIPTIVE
- histogramme de Fatigue (30 bins) + describe()
- crée une colonne "family" à partir du traitement : "carburized" si CT > 30, sinon "hardened and tempered" si THT > 30, sinon "normalized". Elle ne sera pas une entrée du modèle, seulement pour l'analyse et le split
- affiche count/min/mean/max de Fatigue par famille et un histogramme superposé coloré par famille
- trace en barres horizontales la corrélation de chaque entrée avec Fatigue
- crée un identifiant d'acier "steel_id" : deux lignes sont le même acier si elles ont les mêmes C, Si, Mn, P, S, Ni, Cr, Cu, Mo, RedRatio, dA, dB, dC (groupby + ngroup). Affiche le nombre d'aciers différents et la répartition du nombre de lignes par acier

PROMPT 3 - NETTOYAGE ET SPLIT
- supprime seulement Sl. No., sauvegarde fatigue_clean.csv
- ne scale pas ici, ce sera fait dans un pipeline
- fais un split train / validation / test 70/15/15 PAR ACIER et pas par ligne : fais une Series avec une ligne par steel_id et sa famille, puis train_test_split sur les steel_id avec test_size=0.15, stratify=famille, random_state=42 ; puis un deuxième train_test_split sur le reste avec test_size=0.15/0.85, stratify, random_state=42. Chaque ligne va dans le set de son acier
- affiche un tableau avec le nombre de lignes par famille dans chaque set, le total, le % et le nombre d'aciers ; vérifie qu'aucun acier n'est partagé entre deux sets
- prépare X_train, y_train, X_val, y_val, X_test, y_test avec les 25 entrées

PROMPT 4 - BASELINE
- écris une fonction scores qui renvoie RMSE (MPa), RMSE / moyenne (%) et R²
- modèle de référence : une petite classe MeanValue qui prédit toujours la moyenne de y_train
- baseline : Pipeline(StandardScaler, LinearRegression), entraînée sur le train
- tableau des scores des deux modèles sur train et validation
- scatter prédit vs réel sur la validation, coloré par famille, avec la diagonale ; RMSE et erreur moyenne par famille
- barres horizontales des coefficients de la régression, commente CT et DT
- sur train + validation, compare une cross validation 5 folds KFold(shuffle=True, random_state=0) et une GroupKFold(5) avec groups=steel_id (scoring neg RMSE). Conclus sur le choix du split

PROMPT 5 - CHOIX DU MODÈLE
Fixe les règles AVANT les résultats et écris-les dans une cellule markdown :
1. chaque modèle est réglé avec GridSearchCV, cv=GroupKFold(5), groups=steel_id du train, sur le train seulement, scoring neg RMSE
2. on garde le modèle qui a le plus petit RMSE sur la validation, et on vérifie que la CV donne le même classement
3. le test n'est pas utilisé
Modèles (scaler dans le pipeline pour ceux qui en ont besoin) et grilles :
- LinearRegression (aucun paramètre)
- PolynomialFeatures + LinearRegression : degree 1, 2, 3
- DecisionTreeRegressor(random_state=0) : max_depth 2,3,4,5,6,8,10,None ; min_samples_leaf 1,2,5,10
- KNeighborsRegressor : n_neighbors 1,2,3,5,7,10,15,20 ; weights uniform, distance
- SVR (kernel rbf) : C 1,10,100,1000,10000,100000 ; gamma 0.0001,0.001,0.01,0.1,1
- RandomForestRegressor(random_state=0) : n_estimators 100,300 ; max_depth None,5,10 ; min_samples_leaf 1,3,5
- GradientBoostingRegressor(random_state=0) : n_estimators 100,300,500 ; learning_rate 0.02,0.05,0.1,0.2 ; max_depth 2 à 6
Tableau trié par RMSE validation : meilleurs paramètres, CV RMSE moyenne ± écart-type, RMSE train, RMSE validation, gain par rapport à la baseline. Graphique en barres CV vs validation avec une ligne pour la baseline. Applique la règle et annonce le modèle choisi. Pour le SVR, trace la heatmap du RMSE CV pour chaque (C, gamma) et vérifie que le meilleur point n'est pas au bord de la grille.

PROMPT 6 - FEATURE SELECTION ET ANALYSE D'ERREUR
Sur le modèle choisi à l'étape 5 avec ses hyperparamètres :
- teste 3 méthodes de feature selection dans le pipeline (scaler -> sélection -> modèle), avec la même GroupKFold :
  filter : SelectKBest(partial(mutual_info_regression, random_state=0)), k = 5,10,15,20,25
  wrapper : RFE(LinearRegression()), n_features_to_select = 5,10,15,20,25
  embedded : SelectFromModel(Lasso(max_iter=10000)), 5 valeurs d'alpha (par exemple 0.01, 0.1, 1, 5, 10)
- courbe du RMSE CV en fonction du nombre d'entrées pour chaque méthode, avec une ligne pour le modèle sur les 25 entrées
- règle : on garde une sélection seulement si elle baisse le RMSE ; vérifie sur la validation ; affiche les colonnes retirées par le Lasso
- analyse d'erreur sur la validation : scatter prédit vs réel baseline et modèle choisi côte à côte, RMSE par famille pour les deux, et les 5 plus grosses erreurs (avec Sl. No. d'origine)
- écris les limites (taille, groupes rares, validation vs CV)

PROMPT 7 - ÉVALUATION FINALE
Ne change plus aucun choix.
- réentraîne le modèle final et la baseline sur train + validation, puis évalue-les une seule fois sur le test (RMSE, RMSE/moyenne, R²)
- tableau qui compare CV, validation et test pour les deux
- même modèle entraîné sur le train seul, évalué sur le test, pour voir l'effet de la quantité de données
- pour comparer seulement (sans changer le choix), évalue aussi tous les autres modèles réglés sur le test, avec un graphique validation vs test
- RMSE par famille sur le test, erreur moyenne par famille, scatter prédit vs réel ; regarde les 2 plus grosses erreurs et compare les entrées et la Fatigue des aciers voisins dans le fichier d'origine

PROMPT 8 - INTERPRÉTATION ET CONCLUSION
- prends un acier trempé-revenu du test qui a 3 essais à 3 TT différents. Fais varier une seule entrée à la fois : TT de 420 à 680 °C, puis C de 0.2 à 0.6 %, et trace la prédiction du modèle final (avec les vrais essais en points pour TT). Donne la pente en MPa/°C et en MPa par 0.1 % de C, et dis si c'est cohérent avec la métallurgie
- écris une fonction predict_fatigue(entrées) et montre un exemple sur un acier cémenté du test, puis avec une TT modifiée
- conclusion : réponse à la question de départ avec les chiffres du test, limites, et 3-4 pistes d'amélioration
