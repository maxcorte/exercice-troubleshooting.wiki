## Enoncé

Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL "http://www/" dans son navigateur. Depuis peu, cela ne fonctionne plus. Récemment, l'administrateur système a été renvoyé suite à une faute grave. Il semblerait qu'il soit parti en laissant quelques "surprises" dans les configurations. Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?

### Les outils utilisés

- **ping**: Cette commande a pour objectif d'analyser la connectivité d'un client au réseau. On peut utiliser la commande ping avec une adresse IP ou une URL et voir s'ils répondent.

- **nslookup**: Cette commande permet de faire une requête à un DNS avec un nom de domaine et recevoir son adresse IP (vice versa). Mon utilisation : J'ai utilisé cette commande pour analyser à quel IP était envoyé le domaine www.woodytoys.lab depuis le directeur.

- **netstat**: Cette commande permet de voir les informations qui se passent sur le réseau. J'ai utilisé le paramètre -a pour afficher les ports TCP et UDP sur lesquels l'ordinateur est à l'écoute. J'ai utilisé cette commande pour voir sur quel port le serveur web était à l'écoute.

- **PS**: Affiche les informations des processus en cours. J'ai ajouté l'argument -A pour voir les processus de tous les utilisateurs. J'ai utilisé cette commande pour pouvoir tuer le DHCP et le relancer par la suite avec la nouvelle configuration.

---
![1](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/4e41c7d4-c92f-487c-bdf6-54c2591a2839)
---

- **links**: Cette commande permet d'ouvrir un site web à partir d'une URL en ligne de commande. Cela confirme le bon fonctionnement de la connexion (de la part du DNS, SOA et serveur web). J’ai utilisé cette commande pour vérifier si mon client sait bien se connecter au site web http://www.woodytoys.lab/ et http://www/.

- **Wireshark**: Cette application permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Cela facilite la détection d'erreurs dans le protocole et vérifier ce qu'il envoie.

### Première erreur

J'ai essayé de ping www.woodytoys.lab depuis le client (sur un malentendu cela peut passer), après avoir tout lancé.

---
![2](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/747ec338-d86a-4154-9a6f-382b3e313e76)
---

Bon cela n'est pas passé, mais grâce à cela je visualise la première erreur. Le serveur DNS considère que l'adresse du serveur WEB est 192.168.0.7 alors que celui-ci possède l'adresse 192.168.0.4. Je fais un nslookup pour connaître l'IP du nom de domaine www.woodytoys.lab (selon le DNS), on peut visualiser ça via une trace wireshark.

![trace 1](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/07549e96-4517-4c9b-8935-94e813f05cfc)

Cette trace nous dit que le DNS va demander au SOA en 192.168.0.2 quel est IP pour ce nom de domaine : www.woodytoys.lab et celui-ci va répondre avec ce qu'il a comme informations dans ses fichiers de zone, donc 192.168.0.7. Il faut changer cela dans les fichiers de configurations de zone de celui-ci en /etc/bind/woodytoys-lab.zone pour changer l'adresse IP du serveur web.

Une fois cela fait, on peut redémarrer le SOA et aussi le résolveur. On peut donc refaire un nslookup www.woodytoys.lab depuis le directeur et on voit sur la trace Wireshark au niveau du SOA qu'il renvoie bien la bonne IP du serveur WEB 192.168.0.4.

---
![trace 1](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/e61b80cc-741b-4d89-9b93-09bbc5392f74)
---

### Seconde erreur

J'ai ensuite essayé un links http://www.woodytoys.lab (sur un malentendu cela passe) mais la connexion est refusée. Si nous analysons le tout sur Wireshark, on peut voir que le directeur tente de communiquer sur le port 80 mais aucune réponse, la communication se termine donc avec un RST ACK pour dire que la connexion est directement fermée.

---
![trace 2](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/2eeffe97-c4a7-4b85-bd26-b4a1f484e824)
---

Pour régler ce souci, on peut aller dans la configuration du serveur WEB et faire en sorte qu'il écoute sur le port 80 et non localhost:80 qui était défini par défaut.

On peut relancer le serveur WEB avec la commande apache2ctl start et refaire la commande links http://www.woodytoys.lab avec le directeur. On peut vérifier sur le serveur web avec la commande netstat -an sur quel port il est en train d'écouter, on va bien y retrouver le port 80.

---
![3](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/c6519eab-51d0-41f7-991b-0e58cf63de8c)
---

### Troisième erreur

On peut maintenant aller sur le site [www.woodytoys.lab](http://www.woodytoys.lab/) depuis le directeur, mais celui-ci nous avait demandé aussi de pouvoir y aller en tapant l'url htpp://www. Une fois Wireshark lancé, on va tester ce que le directeur veut, avec la commande links htpp://www. Malheureusement cela ne marche pas et on peut lire qu'il n'a pas trouvé d'host. On peut regarder dans Wireshark ce qu'il a envoyé et reçu comme requête.

---
![trace 3](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/30096ff9-b2a2-4a59-9e55-fc444fe928e0)
---

Après de nombreuses requêtes au DNS pour résoudre la requête, le serveur DNS va répondre avec un serveur Failure (le DNS n'a pas trouvé ce qui lui a été demandé). En regardant de plus près, j'ai remarqué que le directeur fait une requête pour www.woodytoys.tab et non .lab. Comme toutes les informations réseau viennent du DHCP, j'ai décidé d'y jeter un œil.

Dans le fichier de configuration du dhcp qui se situe en etc/dhcp/dhcpd.conf, j'ai modifié le t en l au niveau du nom de domaine distribué. On peut redémarrer le DHCP en 'killant' le processus dhcpd en cours (on retrouve le PID avec la commande ps -A) pour ensuite faire la commande dhcpd pour démarrer le dhcp.

Pour continuer, on doit réinitialiser du côté client les informations qu'il a reçues de l'ancien dhcp avec la commande dhclient -r | dhclient. Pour finir, le directeur va retenter de lancer la commande links htpp://www qui va ici fonctionner. On peut aussi le voir avec la requête qu'envoie le directeur dans Wireshark que le dhcp répond correctement avec IP du serveur WEB (192.168.0.4) car la requête avec le bon a maintenant le bon nom de domaine.

---
![trace 3](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/7d9c5e8f-4465-416f-b281-618ecf9c97b0)
---

Le serveur WEB va autoriser qu'une requête www soit utilisée, car dans sa configuration on peut utiliser cette abréviation alias ci pour récupérer les fichiers HTML.

---
![4](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/2df446d1-1be8-4514-8c42-10172df05280)
```
Lien des traces : https://github.com/maxcorte/exercice-troubleshooting