L'application est disponible [ici](https://takecare-47421.web.app/)

### Clonez le repository pour avoir le code en local et le modifier/tester à votre guise.

## Pre-requis 


* Node js
* Python 3

    Avant de commencer, rassurez vous d'avoir installé ces deux outils sur votre PC, si c'est pas le cas, vous trouverez comment le faire ici [Node JS](https://www.youtube.com/watch?v=qYwLOXjAiwM) et ici [Python 3](https://www.youtube.com/watch?v=bnhQBUEpWlg)

    Ensuite vous  remarquerez que nous avons structurés notre code en deux principales parties Backend et Front end.<br>
    Vous devez tout d'abord vous rendre dans le dossier backend pour l'installation des librairies nécessaires au bon fonctionnement de ce dernier, celles-ci sont présentes dans le fichier requirements.txt. Pour installer les différentes librairies, il vous faudra entrer la commande suivante depuis le dossier backend 
    > pip install -r requirements.txt 
    
    Ensuite vous pourrez lancer le backend grace à la commande 
    > python app.py

    Une fois cela fait, vous pouvez passer à l’exécution du front end.<br>
    Rendez vous dans le fichier src se trouvant dans "front end"/Home/home

    Vous aurez besoin d'installer quelques modules avant que l'application ne fonctionne correctement 

    > npm install socket.io-client<br>
    > npm install axios<br>
    > npm install react-router<br>
    > npm install @syncfusion/ej2-react-schedule --save<br>
    > npm install react-icons<br>
    > npm install local-storage<br>

    
    Ensuite vous pouvez faire **npm start** et vous rendre sur http:localhost:3000
    pour avoir le rendu de l'application.
