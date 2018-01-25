Welcome to the Snake wiki!

**Ajouter le repo et rediriger les push sur le repo commun**

        git clone https://github.com/hanan6/Snake

        cd Snake

        git remote add upstream https://github.com/hanan6/Snake.git

        git fetch upstream

**Configuration (Linux)**


**Quelques étapes de configuration vous seront nécessaire pour pouvoir utiliser Git tranquillement.**
**Les couleurs :**


       git config --global color.diff auto

       git config --global color.status auto

   git config --global color.branch auto


**Les informations diverses**


   git config --global user.name "Votre nom/pseudo"

   git config --global user.email "Votre e-mail utilisé pour vous inscrire sur github"

   git config --global credential.helper cache

   git config --global credential.helper 'cache --timeout=3600' #garde le mot de passe en cache 3600s après  
   authentification réussie, c'est plus pratique


**Utilisation (pour Linux)**


**En seulement 4 étapes !**

  1.Mettre à jour le dossier partagé

    cd "Le chemin vers le dossier cloné"

    git pull

 Rep tant que "Travail non finit"

  2.Faire un changement (travail)

  3.Commiter le changement, càd mise à jour locale (Dire la mise à jour qu'on a effectué lors de nos dernières actions"

    git commit -a

**/!\ si un message d'erreur de la forme :**

**Fichiers non suivis:**

    nom_fichier_01

    nom_fichier_02

    nom_dossier/

    ...
    


**Ajouter les fichiers/dossiers à ajouter sur le repo au commit avec:**

   git add nom_fichier_ou_dossier

   **si tout les fichiers/dossiers listés sont à ajouter:**

     git add -A

Fin rep

4.Pusher votre travail (Mettre à jour le repo)

   git push
