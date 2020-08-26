## Pre-requis

Heroku<br>
Gunicorn<br>
Eventlet<br>

Le front-end et le back-end de notre application ont été déployés sur Heroku.

## 1.Installer les dépendances

Créez un environnement virtuel virtualenv **nom de vote env** python et activez le via  **nom de vote env**\Scripts\activate pour les utilisateurs windows ou **nom de vote env**/Scripts/activate pour linux et macos.<br>

Entrez la commande **pip freeze > requirements.txt**, ceci va copier tous les modules de votre projet dans le fichier requirements.txt. Ce fichier sera utilisé plus tard par heroku.<br>

Ensuite vous devez installer guinicorn (**pip install gunicorn**) et eventlet (**pip install -U eventlet**)

Gunicorn va jouer le rôle de serveur pour flask et eventlet va servir socketio.


## 2. Deployer le serveur Flask

Ceci a été accomplie a l'aide de [Heroku](https://devcenter.heroku.com/articles/heroku-cli).<br>

* Rendez vous sur le site et créer une nouvelle application.
* Depuis le terminal rendez vous dans votre dossier src(celui de votre serveur flask) et tapez la commande _**heroku login**_(ceci permet de ce connecter a heroku)
* Initialiser un repository github a l'aide de la commande git init
* Entrez la commande heroku git:remote -a **nom de votre app** pour vous connecter a votre repository
* git add .
* git commit -am **message**
* git push
* Ouvrez le lien qui s'affiche dans votre console.


## 3.Deployer la BDD

Pour ce projet, nous avons utilisé  [https://www.freemysqlhosting.net/](https://www.freemysqlhosting.net/) pour heberger notre BDD<br>
Il vous suffit de créer un compte et vous connecter à la BDD à l'aide des identifiants que vous allez recevoir.