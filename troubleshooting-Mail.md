Delcorte Maxime 2TL2

### Situation 1

**Manipulations au préalable :**
- Démarrer tous les différents serveurs (dhcp, resolver, soa, mail (dovecot, postfix))

**Situation et énoncé du problème:**
Symptôme: Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.

**Outils utilisés et résultats collectés:**
- Vérification de l'état des différents serveurs à l'aide des commandes (`ps -A` et `netstat -nltp`) : OK
- Ping + IP du serveur pour vérifier la connectivité du serveur mail : OK
- Envoi d'un mail via mutt sur le poste client 1 (connecté en tant qu'utilisateur toto) : SMTP session failed.

---

![1](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/8f8750e8-deb4-4df9-bf87-d8330eba51b5)

---

**Observation et déduction:**
La joignabilité au serveur est correcte. Étant donné que le problème est lié à l'envoi de mail, cela m' indique que la configuration de Postfix en est sûrement la source.

**Description du problème:**
Dans le fichier de configuration `main.cf`, je constate une erreur à la ligne concernant l'adresse du réseau :

---

![2](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/47eab258-1795-42cb-bc54-3fc0a6c5f2fa)

---

L'adresse du réseau acceptant les connexions SMTP étant `182.168.0.0/24`, il est donc impossible au client qui se situe sur le réseau `192.168.0.0/24` d'établir une connexion avec Postfix du serveur et donc d'envoyer des mails.

**Solution:**
Corriger l'adresse contenue dans 'mynetworks' et la remplacer par `192.168.0.0/24`.
Pour finir, il suffit de relancer le serveur afin de vérifier que la config a bien été mise à jour et vérifier l'envoi d'un nouveau mail.

### Situation 2

**Manipulations au préalable :**
- Démarrer tous les différents serveurs (dhcp, resolver, soa, mail (dovecot, postfix))

**Situation et énoncé du problème:**
Symptôme: Les employés se plaignent de ne pas savoir consulter leurs mails via mutt.

**Outils utilisés et résultats collectés:**
- Vérification de l'état des différents serveurs à l'aide des commandes (`ps -A` et `netstat -nltp`) : OK
- Ping + IP du serveur pour vérifier la connectivité du serveur mail : OK
- Envoi d'un mail via mutt sur le poste client 1 (connecté en tant qu'utilisateur toto) à l'adresse tutu@formation.lab : OK
- Ouverture de mutt sur le poste client 2 connecté en tant que tutu : OK
- Aucune réception de nouveau mail : KO
- Vérification sur le serveur mail si le mail a bien été reçu dans le fichier `/var/mail/tutu` : OK

**Observation et déduction:**
Le mail envoyé est bel et bien stocké sur le serveur, mais impossible d'en accuser la réception à l'utilisateur 'tutu'. Étant donné que 'mutt' utilise 'dovecot' pour établir la réception de mail des différents utilisateurs, la première chose à faire est d'aller jeter un coup d'œil dans le fichier de configuration de 'dovecot' sur le serveur 'Mail'.

**Description du problème:**
Dans le fichier `dovecot.conf`, je constate que l'adresse de 'mail_location' est erronée. `INBOX=/etc/mail/%u`

---

![3](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/5c107956-c073-4eb2-973e-235534964a44)

---

**Solution:**
Corriger l'adresse contenue dans `mail_location` et remplacer `INBOX=/etc/mail/%u` par `INBOX=/var/mail/%u`.
Le dossier `/var/mail` est le répertoire par défaut de réception de mails des utilisateurs.

---

![4](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/0228fcf6-c152-4740-8971-b142fe5f4eef)

---

Relancer le processus 'dovecot' et relancer 'mutt' chez l'utilisateur tutu

---

![5](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/332f7e7d-dba8-4f60-8fc6-59a539a61832)



