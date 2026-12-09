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



PROMPT 0
je dois faire un projet de machine learning ou le but est de modeliser la resistance a la fatigue d'un acier. Je t'ai mit le dossier avec le dataset et les consignes, tu vas m'aider a coder le notebook python

PROMPT 1
On va commencer par verifier la qualité des données dans le notebook. charge le csv, affiche la taille du dataset, le nombre de valeur manquante et de doublon. Regarde aussi si il y a des lignes qui ont les meme input mais pas la meme sortie. pour chq colonne affiche le min la moyenne et le max


PROMPT 2

ok maintenant l'analyse. histogramme de la fatigue avec 30 bins + un describe. crée une colonne family a partir du traitement : carburized si CT > 30, sinon hardened and tempered si THT > 30, sinon normalized. elle sert pas d'entrée au modèle c'est juste pour analyser et pour le split. affiche count min mean max de la fatigue par famille et un histogramme avec les familles en couleur. après fait les corrélations de chaque entrée avec la fatigue en barres horizontales. et enfin crée un steel_id, en gros deux lignes c'est le même acier si elles ont les mêmes C Si Mn P S Ni Cr Cu Mo RedRatio dA dB dC (groupby + ngroup). dit moi combien y a d'aciers différents et combien de lignes par acier

PROMPT 3
nettoyage et split. supprime juste Sl. No. et sauvegarde en fatigue_clean.csv. scale pas maintenant on le fera dans un pipeline. pour le split je veux du 70/15/15 mais PAR ACIER pas par ligne : tu fais une series avec un steel_id par ligne et sa famille, train_test_split sur les steel_id avec test_size=0.15 stratify sur la famille random_state=42, puis un deuxième train_test_split sur le reste avec test_size=0.15/0.85, stratify et random_state=42. chaque ligne va dans le set de son acier. affiche moi un tableau avec le nombre de lignes par famille dans chaque set, le total, le % et le nombre d'aciers, et vérifie qu'aucun acier est dans deux sets en même temps. prépare X_train y_train X_val y_val X_test y_test avec les 25 entrées

PROMPT 4
maintenant la baseline. fait une fonction scores qui renvoie le RMSE en MPa, le RMSE / moyenne en % et le R². fait un modèle de référence tout bête, une classe MeanValue qui prédit toujours la moyenne de y_train. la baseline c'est un Pipeline StandardScaler + LinearRegression entrainé sur le train. met les scores des deux sur train et validation dans un tableau. après fait le scatter prédit vs réel sur la validation avec les familles en couleur et la diagonale, et le RMSE et l'erreur moyenne par famille. affiche aussi les coefficients en barres horizontales et commente CT et DT. pour finir sur train + validation compare une cross val 5 folds KFold(shuffle=True, random_state=0) et une GroupKFold(5) avec groups=steel_id (scoring neg RMSE), et dit moi ce que ça veut dire pour le split

PROMPT 5
on passe au choix du modèle. avant de lancer quoi que ce soit écrit les règles dans une cellule markdown : chaque modèle est réglé avec GridSearchCV, cv=GroupKFold(5) avec groups=steel_id, que sur le train, scoring neg RMSE. on garde celui qui a le plus petit RMSE en validation et on vérifie que la cross val donne le même classement. on touche pas au test. les modèles (avec scaler dans le pipeline quand il faut) :
LinearRegression sans paramètre
PolynomialFeatures + LinearRegression degree 1 2 3
DecisionTreeRegressor(random_state=0) max_depth 2,3,4,5,6,8,10,None et min_samples_leaf 1,2,5,10
KNeighborsRegressor n_neighbors 1,2,3,5,7,10,15,20 et weights uniform ou distance
SVR rbf C 1,10,100,1000,10000,100000 et gamma 0.0001,0.001,0.01,0.1,1
RandomForestRegressor(random_state=0) n_estimators 100,300 max_depth None,5,10 min_samples_leaf 1,3,5
GradientBoostingRegressor(random_state=0) n_estimators 100,300,500 learning_rate 0.02,0.05,0.1,0.2 max_depth de 2 a 6
fait un tableau trié par RMSE validation avec les meilleurs paramètres, le RMSE cv moyen ± écart type, le RMSE train, le RMSE validation et le gain par rapport a la baseline. un graphique en barres cv vs validation avec une ligne pour la baseline. applique la règle et dit moi quel modèle on garde. pour le SVR fait la heatmap du RMSE cv pour chaque C et gamma et regarde si le meilleur point est pas au bord de la grille

PROMPT 6
sur le modèle qu'on a choisi avec ses hyperparamètres teste les 3 méthodes de feature selection dans le pipeline (scaler puis sélection puis modèle) avec la même GroupKFold :
filter SelectKBest(partial(mutual_info_regression, random_state=0)) avec k = 5,10,15,20,25
wrapper RFE(LinearRegression()) avec n_features_to_select = 5,10,15,20,25
embedded SelectFromModel(Lasso(max_iter=10000)) avec 5 alpha genre 0.01, 0.1, 1, 5, 10
trace le RMSE cv en fonction du nombre d'entrées pour chaque méthode avec une ligne pour le modèle avec les 25 entrées. on garde une sélection que si elle baisse le RMSE, vérifie sur la validation et montre moi les colonnes que le lasso enlève. après fait l'analyse d'erreur sur la validation : scatter prédit vs réel baseline et modèle choisi côte a côte, RMSE par famille pour les deux, et les 5 plus grosses erreurs avec le Sl. No. d'origine. écrit aussi les limites (taille du dataset, groupes rares, validation vs cv)

PROMPT 7
évaluation finale, on change plus rien. réentraine le modèle final et la baseline sur train + validation et évalue les une seule fois sur le test (RMSE, RMSE/moyenne, R²). fait un tableau qui compare cv, validation et test pour les deux. entraine aussi le même modèle que sur le train pour voir si plus de données ça aide. juste pour comparer (on change pas le choix) évalue aussi les autres modèles réglés sur le test avec un graphique validation vs test. après RMSE et erreur moyenne par famille sur le test, scatter prédit vs réel, et regarde les 2 plus grosses erreurs en comparant les entrées et la fatigue avec les aciers d'a côté dans le fichier d'origine

PROMPT 8
dernière étape. prend un acier trempé revenu du test qui a 3 essais a 3 TT différents et fait varier une seule entrée a la fois : TT de 420 a 680°C puis C de 0.2 a 0.6%, trace la prédiction du modèle final (avec les vrais essais en points pour TT). donne la pente en MPa/°C et en MPa pour 0.1% de C et dit moi si c'est cohérent avec la métallurgie. écrit une fonction predict_fatigue qui prend les entrées et montre un exemple sur un acier cémenté du test, puis avec une TT changée. et fait la conclusion : réponse a la question de départ avec les chiffres du test, les limites et 3-4 pistes d'amélioration
embelli

