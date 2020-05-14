# Politique de sécurité de l’application web TakeCare

TODO:
* Identifier les biens à protéger
* Identifier les vulnérabilités et menaces de notre application
* Déterminer les risques de chaque menace
* Identifier les contre-mesures
* Mise en place(implémentation) des contre-mesures

1. ##  **Sécurité de l’infrastructure**<br/>
    * Communication en HTTPS <br />
         Utilisation d'un certificat SSL (Let's encrypt) sur notre VPS lors de l'hébergement
    * Sécurisation du serveur : 
      <ul>
         <li>Services nécessaires uniquement</li>
         <li>NGINX</li>
       </ul>


2. ##  **Sécurité de l’application**<br/>

**-_Cross Site Scripting (XSS) :_** vulnérabilité qui permet à l’attaquant d’injecter des scripts côté client dans la page web,de contourner les contrôles d’accès et de voler des sessions,cookies des utilisateurs de l’appli.<br/>
**_Contre-mesure :_** Le Framework que nous utilisons pour notre projet (React JS ) s’occupe déjà d'échapper  tout code JSX qui n’est pas explicitement écrit dans le code de notre application.<br />

**-_Authentification :_** <br/>
                   <p>Enfin de garantir la complexité du mot de passe des utilisateurs un système de vérification a été mis sur pied lors de la création des comptes.Celui ci a pour rôle de vérifier que le mot de passe de l'utilisateur soit assez complexe pour rendre difficile toute tentatives de piratage par bruteforce<br/><br/>
Au niveau du stockage des mots de passe, nous avons utiliser **flask-bcrypt** une extension de flask qui permet de produire un hash code a partir du mot de passe et c'est celui ci qui est stocker dans notre BDD.<br/><br/>
Au niveau de notre session flask, nous avons utilisé la librairie **secrets** qui est une extension de flask permettant de générer des nombres aléatoires.Le résultat généré est utilisé comme code secret pour notre session. </p>


**-_Injection SQL :_** Vulnérabilité qui permet à l'attaquant d'injecter du code SQL dans une requete et de pouvoir interagir avec notre base de données.<br />
**_Contre-mesure :_** Utilisation des requêtes SQL paramétrées (requêtes à trous envoyées au serveur SQL, serveur à qui l'on envoie par la suite les paramètres qui boucheront les trous), ainsi c'est le SGBD qui se charge d'échapper les caractères selon le type des paramètres.




3. ##  **Sécurité des données**<br />



