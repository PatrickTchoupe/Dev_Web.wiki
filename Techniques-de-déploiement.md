## Pre-requis

Heroku<br>
Gunicorn<br>
Eventlet<br>


### 1. Servir notre front-end react par notre application flask
Vous pouvez retrouver le tutoriel qui nous a permis d’accomplir cela ici [serve react with flask](https://blog.learningdollars.com/2019/11/29/how-to-serve-a-reactapp-with-a-flask-server/)<br>

### 2.Installer les dépendances
créez un environnement virtuel virtualenv **nom de vote env** python et activez le **nom de vote env**\Scripts\activate pour les utilisateur windows ou **nom de vote env**/Scripts/activate pour linux et macos.<br>
Tapez la commande pip freeze > requirements.txt ceci va copier touts le module de votre projet dans le fichier requirements.txt. Ce fichier sera utilisé plus tard par heroku<br>
Ensuite vous devez installer guinicon (pip install gunicorn) et eventlet (pip install -U eventlet)
gunicorn va jouer le rôle  de serveur pour flask et eventlet va servir socketio


### 3. Deployer le serveur Flask
Ceci a été accomplie a l'aide de [Heroku](https://devcenter.heroku.com/articles/heroku-cli).<br>
* Rendez vous sur le site et créer une nouvelle application.
* Depuis le terminal rendez vous dans votre dossier src(celui de votre serveur flask) et tapez la commande _**heroku login**_(ceci permet de ce connecter a heroku)
* initialiser un repository github a l'aide de la commande git init
* tapez la commande heroku git:remote -a **nom de votre app** pour vous connecter a votre repository
* git add .
* git commit -am **message**
* git push
* Ouvrez le lien qui s'affiche dans votre console.


## Deployer la BDD
Pour ce projet nous avons utiliser  [https://www.freemysqlhosting.net/](https://www.freemysqlhosting.net/) pour heberger notre BDD<br>
Il vous suffis de créer un compte et vous connecter a la BDD a l'aide des identifiants que vous allez recevoir