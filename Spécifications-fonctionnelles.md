
Cette page est la spécification fonctionnelle de l'application. 

# Règles du jeu

L'application est un jeu à base de question. Chaque question permet de trouver une lettre. L'ensemble des lettres de toutes les questions forme un mot ou une expression. 

## Les questions

Les joueurs vont trouver dans le lieu du jeu des affiches avec des QR Code. L'application permet de scanner un QRCode afin d'ouvrir la question correspondante. La réponse est un seul mot.
Le joueur a droit  autant de tentative que souhaité. 
Lorsqu'il trouve la bonne réponse une lettre du mot s'affiche en surbrillance et la lettre vient s'ajouter à sa liste de lettre déjà trouvée.

## Le QRCode
Le QR code est l'encodage d'une url contenant le n° de question et un nombre aléatoire le nombre aléatoire associé à la question. L'objectif est de limiter fortement le forçage de l'url.

## Challenge du mot
L'objectif du jeu est trouver un mot code. L'application doit afficher en permanence : 

- la liste des lettres trouvées
- un bouton/lien pour tenter de saisir une proposition de de mot code
- un indicateur sur le nombre de lettre

Une page dédié permet de saisir une proposition de code. Le nombre de tentative n'est pas limitée.
La validation du mot s'effectue par le backend de l'application.

# Sécurité

Les utilisateurs sont authentifiées par un couple email/password qu'ils choisissent lors de leur 1ère connexion.
La page doit avertir que l'application ne garde pas leur email au dela du jeu.

# Administration
 
Le quizz peut être fermé/en pause pour stopper le jeu et permettre la designation du vainqueurs

Option Admin 
- avec le listing des participants (nb question, tentatives, trouvé?)
- tirage au sort du vainqueurs
- reset des datas

# Planning 

Dead line dev : 07 oct
Dead line recette: fin oct




Page login
Page de scan
Page Home
Page saisie de reponse à la question 
Page de saisie de la reponse globale
Page admin liste des joueurs


Collections :
- quizz (Questions et la bonne réponse
- User
