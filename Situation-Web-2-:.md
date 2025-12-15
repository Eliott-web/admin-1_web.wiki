# Toubleshooting WEB
* Auteur(s) : Sauvenière Eliott
* Date : 15 décembre 2025
* Usage des IAG : Aucun.

## 1. Bug Report
* Retour utilisateurs : le site principal www.woodytoys.lab ne s’affiche plus correctement.
Les constats montrent que seule la page index.html est accessible en accès direct, tandis que l’URL racine reste indisponible.
Le blog blog.woodytoys.lab fonctionne normalement.
Les rapports indiquent que la dernière modification apportée au serveur web correspond à une maintenance récente effectuée par un stagiaire.

* Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela:
  * Nous devons démarrer le logiciel GNS3 dans la VM fournie, en vérifiant qu'elle dispose d'un accès internet.
  * Démarrer les serveurs DHCP, RESOLVER, SOA et WWW.
  * Pour le serveur DHCP on utilise la commande "dhcpd -d" pour le lancer.
  * Pour le serveur RESOLVER on utilise la commande "named -g" pour le lancer.
  * Pour le serveur SOA on utilise la commande "named -g" pour le lancer.
  * Pour le serveur WWW on utilise la commande "apache2ctl start" pour le lancer.

<img width="720" height="480" alt="labo" src="https://github.com/user-attachments/assets/b2f53ee8-d09c-4026-92f1-67b03f04a0e8" />

* Pour vérifier le problème, j'ouvre la console du DIRECTION et j'utilise la commande "links http://www.woodytoys.lab" et nous remarquons que nous n'avons pas accès a la page web.

## 2. Collecte des symptômes
### Liste des outils :
* ps -A
* netstat -nltpu
* links
* Wireshark
* nano

### Analyse du trafic :
Pour commencer, je lance une capture Wireshark pour pouvoir analyser le trafic sur 


## 3. Identification et description du problème


## 4. Proposition de solution