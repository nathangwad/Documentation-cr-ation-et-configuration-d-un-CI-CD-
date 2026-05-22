## Guide Technique : Mettre en place un pipeline CI/CD avec AWS (EC2), VS Code et GitHub Actions


Ce guide pratique détaille pas à pas la création et la configuration d'un pipeline de Déploiement Continu (CD). À chaque git push sur la branche principale, votre code est automatiquement synchronisé et mis en ligne sur un serveur de production AWS sécurisé.

## Prérequis
Avant de commencer, assurez-vous de disposer de :

Un compte GitHub avec un dépôt pour votre projet (ex: mon projet cocytus).

Visual Studio Code installé sur votre ordinateur.

Un compte AWS actif.

## Étape 1 : Création et Connexion à l'Instance AWS EC2
1.1 Déploiement de la Machine Virtuelle
Connectez-vous à la console AWS, accédez au service EC2 et cliquez sur Lancer une instance.

Choisissez une AMI Debian (version stable).

Dans la section Paire de clés, créez une nouvelle clé (ex: debian.pem) et téléchargez-la. Conservez ce fichier précieusement.

Configurez le Groupe de Sécurité pour autoriser le trafic SSH (Port 22) et HTTP (Port 80) depuis n'importe où (0.0.0.0/0).

Lancez l'instance et récupérez son IP publique.

## 1.2 Connexion SSH initiale depuis votre machine
Ouvrez votre terminal (Invite de commandes ou Git Bash) sur votre ordinateur et déplacez-vous là où votre clé .pem a été téléchargée :

# Déplacement vers le dossier des téléchargements
- cd ~/Downloads

# Connexion sécurisée à l'instance (Remplacez par votre IP publique)
- ssh -i "debian.pem" admin@VOTRE_IP_PUBLIQUE

## Étape 2 : Configuration du Serveur Web et des Permissions (Sur la VM)

Une fois connecté à votre serveur Debian en SSH, exécutez les commandes suivantes pour préparer l'environnement système :

# 1. Mise à jour des paquets système
sudo apt update 

sudo apt upgrade -y

# 2. Installation des outils requis (Git et le Serveur Web Apache)
sudo apt install git 

sudo apt install apache2 -y

sudo apt install Rsync


# 3. Nettoyage de la page d'accueil par défaut d'Apache
sudo rm /var/www/html/index.html

## Étape Cruciale : Configuration des Droits d'Accès
Par défaut, le dossier web appartient à l'administrateur système. Pour que GitHub Actions puisse y déposer des fichiers sans erreur "Permission Denied", vous devez lier l'utilisateur admin au groupe du serveur web www-data :

# Attribution de la propriété du dossier à l'utilisateur admin et au groupe Apache
sudo chown -R admin:www-data /var/www/html

# Application des permissions de lecture/écriture/exécution adaptées
sudo chmod -R 775 /var/www/html

## Étape 3 : Sécurisation et Variables Secrètes de GitHub
Pour que le script de déploiement puisse interagir avec AWS sans exposer vos identifiants, nous utilisons les GitHub Encrypted Secrets.

Allez sur votre dépôt GitHub, puis dans Settings > Secrets and variables > Actions.

Cliquez sur New repository secret pour créer les 3 variables suivantes :

# Nom du Secret

- SERVER_IP:L'adresse IP publique de votre instance AWS EC2.

- SERVER_USER: L'utilisateur Linux par défaut de la machine (admin pour Debian).

- SSH_PRIVATE_KEY:Ouvrez votre fichier debian.pem sur votre ordinateur avec un bloc-notes, copiez l'intégralité du texte (lignes -----BEGIN ... et -----END ... incluses) et collez-le ici.

## Étape 4 : Configuration du Workflow GitHub Actions

Dans votre projet sur VS Code, vous allez créer la structure qui va accueillir le script d'automatisation.

  1:    À la racine de votre projet, créez un dossier nommé .github.

  2:    À l'intérieur, créez un sous-dossier nommé workflows.

  3:    Dans ce dossier workflows, créez un fichier nommé deploy.yml.

Copiez et collez le code de configuration suivant dans votre fichier deploy.yml :
```
name: Deploy permanent AWS EC2 instance

on:
  push:
    branches:
      - main # Déclenche le déploiement automatique lors d'un push sur main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Extraction du code source (Checkout)
      uses: actions/checkout@v4

    - name: Déploiement des fichiers via Rsync over SSH
      uses: easingthemes/ssh-deploy@main
      with:
        SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
        REMOTE_HOST: ${{ secrets.SERVER_IP }}
        REMOTE_USER: ${{ secrets.SERVER_USER }}
        TARGET: /var/www/html/ # Racine d'Apache configurée à l'étape 2
        EXCLUDE: "/.git/, /.github/"
        # Arguments Rsync permettant une synchronisation propre et la suppression des anciens fichiers obsolètes
        ARGS: "-rlptgoDcv --delete"
````
## Étape Optionnelle : Authentification Git sur le Serveur (PAT)

Note : Grâce au protocole Rsync configuré ci-dessus, les fichiers de votre ordinateur sont directement poussés vers Apache. Cloner le projet sur la VM n'est pas obligatoire pour le fonctionnement du site, mais reste très utile pour déboguer.

Si vous avez besoin de cloner votre code manuellement sur la VM :

1 - Sur GitHub, allez dans votre profil (en haut à droite) > Settings > Developer Settings > Personal access tokens > Tokens (classic).

2 - Générez un nouveau token, nommez-le explicitement et cochez la case repo.

3 - Copiez le jeton généré dans un endroit sûr (il ne s'affichera plus jamais).

4 - Sur votre VM Debian, utilisez ce jeton comme mot de passe pour cloner de manière sécurisée :

sudo git clone https://VOTRE_PSEUDO_GITHUB:VOTRE_TOKEN_CLASSIC@github.com/votre-compte/votre-projet.git

Étape Finale : Déploiement et Vérification
Tout est en place. Il ne reste plus qu'à publier vos modifications depuis le terminal de votre VS Code :

# 1. Indexer les nouveaux fichiers (.github/workflows/deploy.yml inclus)
git add .

# 2. Enregistrer les modifications avec un message clair
git commit -m "feat: infrastructure CI/CD test"

# 3. Envoyer vers GitHub
git push origin main


## Suivi du Déploiement
Rendez-vous immédiatement sur l'onglet Actions de votre dépôt GitHub :

- Vous verrez un disque jaune tournant (ou bleu) : Le serveur GitHub Actions prépare votre conteneur et traite le transfert Rsync vers votre serveur AWS.

- Dès que le voyant passe au vert, votre site est officiellement en ligne !

- Tapez votre http://VOTRE_IP_PUBLIQUE dans votre navigateur pour constater le résultat en temps réel. En cas de non-changement visuel, effectuez un rechargement forcé du cache (Ctrl + F5).
