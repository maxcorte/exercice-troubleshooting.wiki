Delcorte Maxime 2TL2

### Situation

**Symptôme:** L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.

**Outils et commandes:**
- `ps -A` (sur le resolver et le serveur DHCP) pour vérifier que les processus sont actifs sur les serveurs DNS et DHCP.
- `ifconfig` : pour vérifier si le client possède une adresse IP conforme.
- `dhclient` et `dhclient -r` : permettent de renouveler l'adresse IP du client pour vérifier si le serveur DHCP fonctionne correctement.
- `ping 8.8.8.8` : pour vérifier la connectivité de l'hôte, nous avons bel et bien une connectivité.
- `ping www.google.com` : je constate une erreur, probablement liée au résolveur.

**Explication du bug:**
Le client ne possède pas l'adresse du domaine serveur lorsque celui-ci reçoit une adresse du serveur DHCP. Il faut donc modifier le fichier de configuration du DHCP pour que celui-ci communique l'adresse du resolver lorsqu'il distribue les adresses aux clients.

**Proposition de solution:**
1. Modifier le fichier de configuration du DHCP : `nano /etc/dhcp/dhcpd.conf`.
2. Ajouter la ligne manquante : `option domain-name-servers 192.168.0.1;`.

---

<img width="322" alt="image1" src="https://github.com/maxcorte/exercice-troubleshooting/assets/147084320/9781a43f-c428-4e5e-a221-7d077e2e3603">

---

3. Tuer le processus DHCP : `kill (PID du process)`.
4. Relancer le serveur DHCP : `dhcpd -cf /etc/dhcp/dhcpd.conf`.
5. Exécuter `dhclient -r` suivi de `dhclient` pour obtenir une nouvelle adresse.

### Situation 2

**Symptôme:** L'employé occupant le poste "Client-1" a bien accès à Internet mais ne peut plus travailler sur le site intranet de l'entreprise.

**Outils et commandes:**
- `ps -A` sur le serveur DHCP ainsi que le resolver pour vérifier qu'ils tournent correctement.
- `touch var/lib/dhcp/dhcpd.leases` (création du fichier .leases pour faire tourner le serveur DHCP correctement).
- `ping 8.8.8.8` : vérification de la connectivité de l'hôte, tout fonctionne correctement.
- `ping google.com` : vérification si le resolver fonctionne, aucun souci à signaler.
- `ping formation.lab` : "Temporary failure in name resolution".

**Explication du bug:**
Il n'y avait pas de configuration prévue pour la zone `formation.lab` dans le fichier `named.conf` du resolver. Le resolver n'envoyait aucune information au SOA lorsqu'une demande intranet via l'adresse `www.formation.lab` était effectuée.

**Proposition de solution:**
1. Modifier le fichier `named.conf` sur le resolver : `nano /etc/bind/named.conf`.
2. Ajouter une zone pour `formation.lab` avec une configuration de forwarding vers l'adresse du SOA : 
   ```plaintext
   zone "formation.lab" IN {
       type forward;
       forwarders { 192.168.0.2; };
       forward only;
   };
   ```
3. Tuer le processus `named` : `kill (PID du process)`.
4. Relancer le resolver : `named -g`.
5. Tester avec `ping formation.lab` depuis le poste client.

### Situation 3

**Symptôme:** Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet mais ne peut plus travailler sur le site intranet de l'entreprise.

**Outils et commandes:**
- `ps -A` sur le serveur DHCP ainsi que le resolver pour vérifier qu'ils tournent correctement.
- `touch var/lib/dhcp/dhcpd.leases` (création du fichier pour faire tourner le serveur DHCP correctement).
- `ping 8.8.8.8` : vérification de la connectivité de l'hôte, tout fonctionne correctement.
- `ping google.com` : vérification si le resolver fonctionne : ok.
- `ping www.formation.lab` : "Temporary failure in name resolution".

**Explication du bug:**
Il faut vérifier le contenu du fichier `formation.lab`. Malheureusement, après diverses tentatives, la source de l'erreur se trouve probablement au niveau de la zone dans le fichier `formation.lab`, mais le problème n'a pas pu être résolu.

**Proposition de solution:**
- Effectuer une vérification du contenu du fichier `formation.lab`.
- Si le problème persiste, rechercher d'autres sources d'erreur ou demander de l'aide supplémentaire.