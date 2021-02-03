# Bienvenue sur le wiki de Fix !  

## Installation : 

### Serveur Web : 

1. Mettez à jour votre machine
> sudo apt-get update   
> sudo apt-get upgrade  

2. Installez votre serveur LAMP  
> sudo apt-get install apache2 php libapache2-mod-php mariadb-server php-mysql

3. Installez les modules PHP les plus utilisés  
> sudo apt-get install php-curl php-gd php-intl php-json php-mbstring php-xml php-zip

***

### Clonez le projet Fix

1. Installer Git  
> apt-get install git  

2. Déplacez-vous dans les fichiers du serveur web  
> cd /var/www/html/  

3. Clonez le projet Fix
> git clone https://github.com/Nem-developing/Fix.git

***

### Base de données : 

1. Connectez-vous en tant que root sur votre serveur.  

2. Accédez à mysql ou mariadb
> mysql

3. Créez une nouvelle base de donnée
> CREATE DATABASE \`Fix\`;

4. Créer un nouvel utilisateur & mettez-lui un mot de passe sécurisé.
> CREATE USER 'Fix-USER'@'localhost' IDENTIFIED BY 'Fix-PASSWORD';

5. Donnez tout les droits sur la base de donnée "Fix" à l'utilisateur précédemment créé.
> GRANT ALL PRIVILEGES ON \`Fix\`.* TO 'Fix-USER'@'localhost';  

6. Créer la table pour l'onglet connexion.  
  
Sélectionnez la base de donnée concernée :  
> USE Fix;    
  
> CREATE TABLE \`connexion\` ( \`id\` INT PRIMARY KEY NOT NULL AUTO_INCREMENT, \`utilisateur\` varchar(16) NOT NULL, \`motdepasse\` varchar(60) NOT NULL, \`permissions\` int NOT NULL, \`creation\` varchar(10) NOT NULL );

7. Ajoutez des utilisateurs  

Créer un utilisateur possédant seulement les droits de lectures & de création de tickets :
> INSERT INTO \`connexion\` (\`utilisateur\`, \`motdepasse\`, \`permissions\`) VALUES (\'utilisateur1\', \'motdepasse1\', \'0\');  

Créer un utilisateur possédant les droits de lectures, de création de tickets, prendre un ticket en charge et d'archiver seulement les tickets créés par sois-même :
> INSERT INTO \`connexion\` (\`utilisateur\`, \`motdepasse\`, \`permissions\`) VALUES (\'utilisateur2\', \'motdepasse2\', \'1\');  

Créer un utilisateur possédant tout les droits :
> INSERT INTO \`connexion\` (\`utilisateur\`, \`motdepasse\`, \`permissions\`) VALUES (\'utilisateur3\', \'motdepasse3\', \'2\');  



N'oubliez pas de modifier le fichier "config.php" dans le dossier "config".

**Bravo ! Vous avez fini l'installation !**