Delcorte Maxime 2TL2

### Situation 1

**Manipulations au préalable :**
- Démarrer tous les différents serveurs (dhcp, resolver, soa, mail (dovecot, postfix))

**Situation et énoncé du problème:**
Symptôme: Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.

**Outils utilisés et résultats collectés:**
- Vérification de l'état des différents serveurs à l'aide des commandes (`ps -A` et `netstat -nltp`) : OK
- Ping + IP du serveur pour vérifier la connectivité du serveur mail : OK
-Je connecte sur le poste client 1 en tant que "toto": OK -----> trace wireshark

---
![mail](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/e9b6bc9c-937a-470a-b017-68993a663a07)
---

- Envoi d'un mail via mutt sur le poste client 1 (connecté en tant qu'utilisateur toto) : SMTP session failed.

---

![1](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/8f8750e8-deb4-4df9-bf87-d8330eba51b5)

---

**Observation et déduction:**
La connectivité au serveur semble fonctionner correctement. Cependant, étant donné que le problème est spécifiquement lié à l'envoi d'e-mails, cela suggère que l'origine du problème réside probablement dans la configuration de Postfix.

**Description du problème:**
En examinant le fichier de configuration main.cf, j'ai identifié une erreur à la ligne correspondant à l'adresse du réseau.

---

![2](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/47eab258-1795-42cb-bc54-3fc0a6c5f2fa)

---
Je fait une trace wireshark et je me focalise sur le SMTP et bingo :

---
![mail2](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/5a15e269-ca9c-4eac-b2cc-9bbb7b7b7258)
---
Il y a une erreur au niveau du SMTP. L'adresse du réseau autorisant les connexions SMTP est définie comme 182.168.0.0/24. Cependant le client se trouve dans le réseau 192.168.0.0/24. Pour permettre au client d'établir une connexion avec Postfix sur le serveur et d'envoyer des e-mails.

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
- Aucune réception de nouveau mail
- Vérification sur le serveur mail si le mail a bien été reçu dans le fichier `/var/mail/tutu` : OK

**Observation et déduction:**
Le courrier électronique est effectivement stocké sur le serveur, mais il n'est pas possible d'accuser réception à l'utilisateur 'tutu'. Étant donné que 'mutt' utilise 'dovecot' pour gérer la réception des e-mails pour les différents utilisateurs, la première étape consiste à examiner le fichier de configuration de 'dovecot' sur le serveur 'Mail'.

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

Je relance le processus 'dovecot' et 'mutt' chez l'utilisateur tutu et je tente une connection.

---
![mail3](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/48b3dff5-cc3d-4bcb-861a-98d8f6450fdb)-
---

Tout ce passe bien :)
---

![5](https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/332f7e7d-dba8-4f60-8fc6-59a539a61832)



