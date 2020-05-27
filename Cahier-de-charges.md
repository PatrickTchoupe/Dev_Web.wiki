# Projet : SITE DE CONSULTATION MEDICALE.
## Membres du groupe :
* **_Tresor Tekadam_**
* **_Joachim Sanglier_**
* **_Patrick Tchoupe_**
  
---

## Description du projet

### Présentation du client

> Médecin généraliste résidant à Londres.

### Objectifs de l’application web

> L’objectif principal est de proposer des consultations médicales de premier degré à des patients et être en mesure de proposer une expérience de qualité aux utilisateurs.

La cible adressée par le site
* Personnes se trouvant dans des zones blanches médicales
* Personnes en incapacité de déplacement.

Le site a dans un premier temps deux cibles principales mais cela peut s’étendre à toutes personnes ayant besoin d’une consultation médicale.


### Fonctionnalités de l'application

1. Utilisateur : Patient <br>
    En tant que patient je dois pouvoir :
   
    *  Avoir accès à la liste de médecins disponibles sur le site web afin de pouvoir choisir celui qui me convient le mieux(Un patient n'a qu'un seul médecin)
        >Description de la user story : <br>
           Dans L'espace réservé au patient, il dois avoir un onglet sur la navbar "Nos médecins".Cette onglet devra rendre une liste de tout les médecins disponible sur le site.Le nom et et la spécialité du médecin devra aussi est présent. Le patient pourra alors contacter le médecin a l'aide d'un bouton "contacter" qui ce chargera d'envoyer automatiquement une "demande d'assistance" au médecin.un Message dois donc être renvoyer au patient si la demande a bien été envoyé.La consultation ne peut commencer uniquement si le médecin a accepter la demande.<br /><br />
       >Description Technique. : <br/>
 
       Il faudra aller chercher le nom et spécialité de tout les médecins ce trouvant dans le base de donne
Ensuite il suffit juste de créer un composant permettant d'afficher le profil d'un médecin.Des templates html "contacter moi" sont disponible sur w3school bootstrap. Une fois le composant avec la vue construite il suffit de parcourir le tableau contenant la réponse de notre requette et inserer a chaque itéraction les informations de ce medecin dans la carte.<br>
A chaque iteraction de notre boucle on ajoute le composant(carte contenat le lien vers l'image,nom et prenom de chaque medecin) dans un tableau<br>
Il nous suffit donc de rendre ce tableau pour afficher la liste de tous les médecin<br>
On peut ce servir de react routeur  pour lier l'onglet Nos médecins de la navBar au composant qui contient la liste des médecins<br>
Si me patient clique sur contacter il requette est envoyer au serveur qui va ajouter dans une table consulation le id du patient et du medecin  en question avec comme valeur de la colon status "attent"<br>
un message "success" est rendus par le serveur et le message "Demande d'assistance nevoyé" est renvoyé comme confirmation au patient

        >Critère de validation : <br>
C'ette user storie est termine une fois le message "demande envoye" est rendus au patient.Ce message est renvoye uniquement si la requette permettant de contacter le medecin a bie ete envoyé 
    * Entrer en discussion avec mon médecin courant (Discussion écrite exclusivement) afin de lui faire part de mon état de santé.
        >Description de la user story : <br>

        >Critère de validation : <br>
    * Avoir accès à mes informations personnelles afin de les mettre à jour si besoin.
    * Créer un compte afin d'avoir accès aux différentes fonctionnalités du site.
    * Me connecter à mon compte à l'aide de mes identifiants.
    * Avoir accès aux informations de mon médecin.




1. Utilisateur : Medecin <br>
    En tant que médecin je dois pouvoir :
      
      * Avoir accès à la liste des patients souhaitant entrer en contact avec moi afin d'initier la discussion.
        >Description de la user story : <br> 
Procedure(technique) similaire a celle pour récupérer la liste des patients
Ici l'onglet concerne est l"onglet "médecin en attente" la table a interroger est la table consultation et chaque médecin récupère le patient associer a son id<br>
Les buttons présent sur la carte sont (accepter  et refuser)<br>
si le médecin accepte,  une requette est envoye au serveur pour changer la valeur de status dans la base de donnée est changer en "ok"<br>
le patient ne se trouve alors plus dans l'ongle "patient en attente"
Le médecin pourra donc retrouver son patient dans l'onglet "Mon médecin" 
si le médecin refuse, la réquette changera le status en "refuse" et le medecin ne verra plus ce patient dans l'onglet "patient en attente"



        >Critère de validation : <br>
Cette user story est termine une fois la valeur de la colone status est changer en "ok"
      * Avoir accès aux données de mes patients afin de savoir quel traitement lui conseiller et éventuellement,faire des recommandations auprès d'autres médecins lors des discussions. 
        >Description de la user story : <br>

        >Critère de validation : <br>     
      * Avoir accès à mes données personnelles afin de les mettre à jour si besoin.
      * Créer un compte afin d'avoir accès aux différentes fonctionnalités du site.
      * Avoir un agenda personnel afin de planifier des rendez-vous avec mes patients

1. Utilisateur: Administrateur

    En tant que administrateur du site je dois pouvoir:
      *  Avoir la liste des médecins souhaitant s'inscrire sur l'application afin de vérifier leur informations.
      *  Valider/Rejeter la demande d'inscription d'un médecin sur base des informations fournies par celui-ci.


### Contraintes du projet

1. Contraintes en terme de délai<br>
_A partir de la livraison du cahier de charges,nous disposons de 60 jours pour déployer l’application. Ce délai est plutôt limite compte tenu du fait que nous avons d’autres projets en cours._
1. Contrainte technique
      * Technologies à utiliser : Nous travaillerons avec React js en front-end et Flask en back-end et pour la Base de données nous utiliserons MySQL.
      * Le site doit être compatible avec l'ensemble des navigateurs standards : Google Chrome,Androïde, Mozilla Firefox, Internet Explorer, Safari & Opéra.

### Planning

Le projet sera ensuite découpé en 3 phases :

* Phase de prototypage (14 jours environ) : Construction des maquettes, validation des choix d'architectures et de technologies.
* Phase de développement du pilote (1 mois environ) : Développement de l'ensemble des fonctionnalités, intégration des maquettes.
. Phase de test(3 jours) :Test unitaires
* Phase de déploiement (13 jours environ) : Hébergement du site et mise en production.