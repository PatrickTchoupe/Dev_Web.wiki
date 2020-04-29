Welcome to the Dev_Web Groupe 23 wiki!

Projet : SITE DE CONSULTATION MEDICALE.

Membres du groupe :<br>
-<b>Tresor Tekadam</b><br>
-<b>Joachim Sanglier</b><br>
-<b>Patrick Tchoupe</b><br>

<u>Description du projet</u><br><br>
<u>Présentation du client</u><br>
Médecin généraliste résidant à Londres.<br>

<u>Objectifs de l’application web</u><br><br>
L’objectif principal est de proposer des consultations médicales de premier degré à des patients et être en mesure de proposer une expérience de qualité aux utilisateurs.

La cible adressée par le site<br>
	-Personnes se trouvant dans des zones blanches médicales<br>
	-Personnes en incapacité de déplacement.
Le site a dans un premier temps deux cibles principales mais cela peut s’étendre à toutes personnes ayant besoin d’une consultation médicale.<br><br>
 Fonctionnalités du site<br><br>
1-<u>Utilisateur : <b>Patient</b><br></u>
En tant que patient je dois pouvoir :<br><br>
<ul>
      <li>Avoir accès à la liste de médecins disponibles sur le site web afin de pouvoir choisir celui qui me convient le 
  mieux(Un patient n'a qu'un seul médecin)</li>
      <li>Entrer en discussion avec mon médecin courant (Discussion écrite exclusivement)</li>
      <li>Avoir accès à mes informations personelles et les mettre à jour si possible</li>
</ul>    
      
2-<u>Utilisateur : <b>Médecin</b><br></u>

En tant que médecin je dois pouvoir<br><br>
 -Avoir un onglet mes Données ou je peux mettre a jours mes informations personnelles<br><br>
<ul><li>ces informations apparaîtrons sous forme de formulaire éditable</li>
<li>Toute modification dans le formulaire devra être applique directement dans la base de donnée</li>
<li>le médecin dois pouvoir ajouter une photos de profil qui elle aussi devra être stoker dans la BDD</li></ul><br>
    -accéder à la liste de patients en contact avec moi afin de :<br><br>
<ul><li>Discuteer avec ceux ci</li>
<li>Consulter leurs profils</li></ul>
    - acceder a un salon de discussion pour pouvoir meux discuter avec un patient <br>
    - Acceder a l'historique de nos conversations <br><br>
<ul><li> On dois pouvoir stoker l'historique des conversations dans  la session de l'utilisateur</li>
<li>pour ça nous allons opter pour l'api redux-react-session</li>
<li>ces données serons stoker en local chez le client</li></ul>
  - Avoir un agenda pour répertorier les rendez vous prise avec des patient lors des discussions(les rendez vous ne sont pas ajouté automatiquement)<br><br>
   -Faire des recommandations vers d’autres médecins si besoin.<br>
   -<br>

Un utilisateur quelconque sera dans l’obligation de créer un compte afin d’accéder aux fonctionnalités qui lui sont propres.<br>

<u>Contraintes du projet<br></u>

<b>*Contrainte en terme de délai</b> :<br> A partir de la livraison du cahier de charges, nous disposons de 60 jours pour déployer l’application. Ce délai est plutôt limite compte tenu du fait que nous avons d’autres projets en cours.<br>
<b>*Contrainte technique</b> :<br>
   - Technologies à utiliser : Nous travaillons avec react js en front-end et Flask en back-end et pour la BDD nous utilisons mysql
   - Le site doit être compatible avec l'ensemble des navigateurs standards : Google Chrome,
Androïde, Mozilla Firefox, Internet Explorer, Safari & Opéra.

<u>Planning<br></u>
Le projet sera ensuite découpé en 3 phases :<br>

1. Phase de prototypage (14 jours environ) : Construction des maquettes, validation des choix d'architectures et de technologies.<br>
2. Phase de développement du pilote (1 mois environ) : Développement de l'ensemble des fonctionnalités, intégration des maquettes.<br>
3. Phase de déploiement (16 jours environ) : Hébergement du site et mise en production.<br>

