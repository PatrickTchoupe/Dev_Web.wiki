# Politique de sécurité de l’application web TakeCare


## Biens à protéger

* Le serveur
* L'application
* Les données des utilisateurs

## Vulnérabilités 

* Cross Site Scripting (XSS)
* Authentification et gestion de session
* Injection SQL
* DDoS
* Ménace de l'intégrité, disponibilité des données sur le serveur


## Contre-mesures implémentées

1. Sécurité de l’infrastructure
    > * Communication en HTTPS entre le serveur et le client
    > * Mise en place des services nécessaires au sein du serveur
2. Sécurisaté de l'application
    * Cross Site Scripting (XSS) :
        > Le Framework que nous utilisons pour notre projet (React JS ) s’occupe déjà d'échapper  tout code JSX qui n’est pas explicitement écrit dans le code de notre application.
    * Authentification des utilisateurs :
        > Enfin de garantir la complexité du mot de passe des utilisateurs, un système de vérification a été mis sur pied lors de la création des comptes. Celui-ci a pour rôle de vérifier que le mot de passe de l'utilisateur soit assez complexe pour rendre difficile toute tentative de piratage par bruteforce<br/><br/>
        Au niveau du stockage des mots de passe, nous avons utiliser **flask-bcrypt** une extension de flask qui permet de produire un hash code a partir du mot de passe et c'est celui ci qui est stocker dans notre BDD.<br/><br/>
        Au niveau de notre session flask, nous avons utilisé la librairie **secrets** qui est une extension de flask permettant de générer des nombres aléatoires.Le résultat généré est utilisé comme code secret pour notre session.
    * Injection SQL :
        > Utilisation des requêtes SQL paramétrées (requêtes à trous envoyées au serveur SQL, serveur à qui l'on envoie par la suite les paramètres qui boucheront les trous), ainsi c'est le SGBD qui se charge d'échapper les caractères de trop selon le type des paramètres.

3. Sécurité des données :<br>
         Comme sécurité au niveau de la Base de donnée, nous avons modifié notre backend flask de manière à assurer un accès sécurisé à la base de données. Nous utilisons aussi  https://www.freemysqlhosting.net/ pour héberger notre base de données et une grande partie de la sécurité est assuré par ce service.
