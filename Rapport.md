Quelle commande vous permet d'afficher les ports utilisés sur votre machine (serveur)?
ss -tulpn

Quelle commande vous permet d'afficher les ports ouverts sur une machine distante?
Il faut utiliser nmap. nmap[adresse ip de la machine].

Que remarquez vous ?
Cela nous connecte au serveur que l'on vient de créer. Avec le bon port et affiche Hello BTS SIO SLAM !

Sauriez-vous identifier le contenu qui s'affiche dans la page web dans les sources du serveur app.js ?
Hello BTS SIO SLAM !

Rechargez la page web ! Le contenu reste le même pourquoi ? Comment y remédier ?
Le contenu reste le même car le serveur node n'a pas été relancé, il faut le relancer pour voir les modifications se faire.

A quoi correspond le numéro 200 dans le code?
Le 200 correspond au statut HTTP.

Modifiez le message 'Bienvenue sur le site officiel du BTS SIO SLAM' en 'Bienvenue sur le site officiel du BTS SIO SLAM à la Rochelle'.
Rechargez la page, que remarquez vous ?
Les modifications sont instantanés quand on recharge la page.

 Sauvegardez le changement puis rechargez la page web, que remarquez vous ?
 On a un Page: / qui s'affiche dans le terminal.

 Ajoutez un paramètre de requête dans l'url (e.g. http://IP-DU-SERVEUR:8085?test=btssioslam); que remarquez vous ?
 Dans la console il y a écrit : Page: /favicon.ico

 Connaissez vous d'autres méthodes d'affichage dans la console que console.log()?
 console.error();

 Rechargez la page en passant le paramètre name dans l'url. Que remarquez-vous ?
 La page affiche Bonjour + le nom que l'on a passé en paramètre dans l'url.



