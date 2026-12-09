# Prompt Log

## Week 1: 
- what are the "normalized steels" in our dataset ?
- in our project the two spring steels from the test set are both carburized steels ?
- https://www.kaggle.com/code/emrzcn/prediction-of-mechanical-properties-of-steels
if i give this link for our dataset is it enough ? or there is a more precise link to the dataset
- Please write our report for week 1 using our drafts that i give you in sources (use our formulations, write the same way as us)
- i did not ask you to reformulate what was already written at all, i told you to use our same exact english, if it is not perfect it's okay it's our responsability. Now do it again respecting our way of speaking please. And keep the same structure as the one asked for the report
- https://www.kaggle.com/datasets/purushottamnawale/materials?select=Data.csv is this dataset more suited for our project ? because the dataset you validated isn't good even if you said so, because it only contains the elastic domain. Our project was to work with the fracture
- if we choose this csv we can do the project ?

## Week 2
- with this notebook, will it modify the csv ? or is it just inside the notebook ?
first, before answering, check that you are able to open this notebook, do you're not hallucinating
- can you give me a code cell that i can add at the end to save the csv, as a name like "Kaggledata_cleaned.csv"
- can you convert this notebook into a LaTeX report using the same analysis and same way of writing as the one we used in our markdown cells
- did you read the notebook ? were you able to open it ? all the informations you aksed for were in it so it looks like you didn't open it
- what is the purpose of table 1 and why is it put in part 3?

## Week 3:
- can you convert our notebook into a latex code report, considering the code that i provided you for the previous weeks (keep the continuity and our formulations from the notebook)   

## Week 4:
- what would be the consequence of changing the model after seing the results on the test set ? too much optimistic results ? biaises ?
- less stable means less fiable ? can get good results but also bad ones
- higher std for tree models means less stable ? 
- can you convert our notebook into a latex code report, considering the code that i provided you for the previous weeks (keep the continuity and our formulations from the notebook)       


## Presentation
- i can say R² = 0.968 which means that our model understood the data well ? or is there anything better to say ?
- so when i'm speaking, i don't say rmse or root mean squared error (too long), i say overall error ? and for the other two metric what do i say ?
- how can i formulate the purpose of repeating with several random states ,?
- how can i formulate the purpose of averaging the results of the three best models ?

## Understanding the project instructions
- what informations do you have about the final presentation ? what are the instructions ? how are we going the be evaluated ?
- where did you see 3 minutes for the individual oral defense ,
- I want to do Week 3 of the machine learning project, could you please explain me what do i have to do ? there's too much documents explaining the project i'm los
- okay nice, week3 finished, what about week4 ?
- so for the code part in week4 its just evaluation of the final model on the test set ?    
- from what you understand from the project instructions, what are the deliverables for week 2 ? is it a report (PDF), a notebook ? i don't know what to send
- i gave you lab 5 and lab 6, looking at all the documents i gave you what should we do now for the project ?

## Github functionment
- i forgot how to use github, when the repository has been created i have to upload the folder on my computer no ?
- maybe i wasn't clear or maybe i didn't understand you. I have nothing on my computer, just a newly created repository on github, i have to dowload the repository in my folders no ? so i have a version that i comit when i do a change
- the repo isn't mine, it's at that adress : https://github.com/Clemclemleboss/ML-project also i don't have to download anything first ? i really don't know githu b
- i do have collaborator access but i don't want to do that shit on the command window i think there is an app for that, i do mechanical engineering not computer science, if i do that i am lost but i already pasted your first command so it may be cloned i don't know where
- i did some changes on the readme directly on github, then on github desktop i fetched then pulled the changes i made, but then when i open the readme in my folder this one wasn't modified
- can you write the readme of the project knowing what we talked about together and the instructions for the project please ?
- why did you assign tasks in the distribution ? i just a simple readme, like description of the project, repo structure, and ai governance if it is useful
- the latex isn't working in the md format when i open it in notes
- in our case we will juste have normal import in our notebook, those are not very developed libraries i think it will be okay without it
- i want to disable the fact that github desktop considers version changes as real changes in our notebook, guide me through this process

# Prompt Log

je dois faire un projet de machine learning ou le but est de modeliser la resistance a la fatigue d'un acier. Je t'ai mit le dossier avec le dataset et les consignes, tu vas m'aider a coder le notebook python

On va commencer par verifier la qualité des données dans le notebook. charge le csv, affiche la taille du dataset, le nombre de valeur manquante et de doublon. Regarde aussi si il y a des lignes qui ont les meme input mais pas la meme sortie. pour chq colonne affiche le min la moyenne et le max


Ensuite fait l'analyse  de la répartition des différents metaux, sachant qu'il y a 3 famille avec les acier cémenté les trempé et normaux.

pour le nettoyage enleve la première ligne avec le nom des colonnes. split en 70 15 15 pour la train validation et test en groupant bien par acier et en stratifiant par famille d'acier.

on passe a la baseline qui est une regression linéaire, il faut renvoyer le RMSE, RMSE/moy et r carre.

on va maintenant tester plusieurs modèles de régression, règle les hyperparamètres avec une grid search et une cross validation qui garde bien les aciers groupés. choisis le meilleur sur la validation et ne touche pas au test

regarde si on peut enlever des entrées avec de la feature selection pour améliorer le modèle. et fais une analyse des erreurs pour voir où le modèle se trompe le plus, toujours par famille d'acier

on passe à l'évaluation finale sur le test avec le meilleur modèle, compare avec la baseline et avec les autres modèles. regarde aussi les plus grosses erreurs et essaie de comprendre d'où elles viennent

pour finir vérifie si le modèle est cohérent avec la physique, par exemple en faisant varier la température de revenu ou le carbone. fais une petite fonction pour prédire la fatigue d'un nouvel acier
