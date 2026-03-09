## RE: Retours urgents sur l'application et nouvelles demandes

Hello boss,


Concernant les soucis d'applications remontée par le client ( Jean-Marc ).  

Pour le point 1, ce n'est pas uniquement pour la salle 04 mais pour toutes les salles qui ont ce soucis de réservation, j'ai déjà réussi à corriger ce bug en changeant l'appel en base de données dans la webapi dans le fichier **"ResevationRepository.cs"** pour la méthode **"CheckReservationExists"** j'ai annoté en texte le souci principal et l'action faite en commentant l'ancien return de l'application pour garder une trace du changement. Le souci actuel est que l'application plante, donc il me faudrait investiguer un peu plus en profondeur pour régler le souci complet et fournir une solution sans plantage, si tu es d'accord, je peux me plonger dedans dès que tu me donnes ton feu vert.

Pour le point 2, le souci est que lors de l'annulation, on tentait de récupérer une valeur non identifiée, comme l'API renvoie sur cette route un NoContent, il était impossible de récupérer la valeur de la room supprimée, ceci étant côté frontend de l'application React dans le fichier **"ReservationListPage"**, j'ai également commenté le bug et annoté celui-ci, l'idéal serait peut-être d'avoir une route GetById sur les réservation afin de pouvoir avoir un résultat de retour pour afficher ou simplement changer le message comme je l'ai fait actuellement en guise de placeholder ( simplement "Reservation supprimée pour la salle demandée" ), dites-moi ce que vous en pensez, je penses être apte à introduire cette route dans l'API en 2h si nécessaire et que le client désire que le nom de la salle apparraisse dans le toast lors de l'annulation de réservation.

Pour le point 3, il faudrait mettre en place tout le mailer dans le projet Infrastructure de la solution backend, ce qui en soit me prendrait un jour ou deux à mettre complètement en place mais pour celà il me faudrait une adresse email de la part du client ainsi que le sever smtp, port smtp , mot de passe de cette adresse en type "no-reply" pour envoyer les confirmations aux utilisateurs des réservations ( et annulations? à voir avec le client si il désire aussi ce mail en cas d'annulation, quitte à avoir les mains dedans ), et aussi paufiner un template email HTML qui représente bien la marque de l'entreprise afin que les utilisateurs reconnaissent la provenance de l'email.

Pour le point 4, je saurais uniquement faire une application web mobile avec mes connaissances actuelles, je penses que pour pouvoir porter l'application sur le store Apple et Google, il faudrait faire l'application en React Native ce qui pour le moment est en dehors de mon scope, peut-être laisser ce point là à un développeur plus expérimenté ? 

En résumé je penses pouvoir gérer au mieux les trois premiers points avec un bon délai d'une semaine maximum en incluant évidemment la réponse client pour les demandes liées au mailer et prévoir les test d'intégrations nécessaire pour vérifier la bonne mise en place de celui-ci.  

En résumé pour la réunion de dev:  

- Correction du repository défaillant pour inclure des tests de gardes et empêcher l'application de planter, on ne peut plus réserver en double mais correctif supplémentaire à appliquer pour être optimal.
- Côté front, si le client veut une numéro de salle lors de la suppression, il nous faut une nouvelle route dans l'API type **GetById** pour la réservation.
- Mise en place du mailer, faisable mais il nous faut les infos email et serveur, plus un templates pour la/les réponses typer ( création réservation et annulation p-ê).
- Trouver un dev pour porter l'application sur les stores Apple et Google comme demandé par le client ( hors de mon scope perosnnel ).

Cordialement,  
Oliver

> **De :** Jean-Marc (Client - DeskReserve)
> **À :** Équipe de développement
> **Objet :** Retours urgents sur l'application et nouvelles demandes
> 
> Bonjour l'équipe,
> 
> L'application tourne bien globalement, mais nous avons eu quelques retours de nos utilisateurs cette semaine. Il faudrait traiter ces points le plus rapidement possible :
> 
> **1. Problème de réservation :** Plusieurs employés ont réussi à réserver le bureau "OpenSpace-A4" mardi dernier pour la même journée. Ça a créé des conflits sur place. Il ne devrait pas être possible de réserver un bureau s'il est déjà pris à cette date.
> 
> **2. Bug lors de l'annulation :** Quand un utilisateur clique sur "Annuler ma réservation", la réservation est bien supprimée (je le vois dans la base de données), mais l'application web fige complètement et affiche un écran blanc. Il faut rafraîchir la page pour que ça revienne à la normale.
> 
> **3. Confirmation par e-mail :** Actuellement, les gens ne sont pas sûrs que leur réservation a fonctionné. Je voudrais que l'application envoie automatiquement un e-mail de confirmation à l'utilisateur dès qu'il valide sa réservation. Merci de mettre ça en place.
> 
> **4. Application Mobile :** Notre direction est très contente du projet et souhaite passer à la vitesse supérieure. Puisque vous avez fait l'application web en React, nous voulons que l'application soit disponible au téléchargement sur l'Apple App Store et le Google Play Store d'ici la semaine prochaine. Merci de faire le changement de plateforme.
> 
> J'attends votre retour rapide sur ces points.
> 
> Cordialement,  
> Jean-Marc