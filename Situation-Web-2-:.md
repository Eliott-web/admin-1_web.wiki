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
Pour commencer, je lance une capture Wireshark pour pouvoir analyser le trafic des différentes actions que je vais exécuter et voir les potentielles erreurs.  
Une fois la capture lancé je réessaie de me connecter au site Woodytoys avec la commande ```links http://www.woodytoys.lab```.
<img width="1440" height="720" alt="wireshark" src="https://github.com/user-attachments/assets/3be28aa2-8839-4b53-843c-454627815d88" />

Je vais vérifier que Apache écoute le bon port. Pour ce faire, je vais utiliser la commande ```netstat -nltpu``` pour afficher les port écouter.
```
root@www:/# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp6       0      0 :::80                   :::*                    LISTEN      979/apache2   
```
Ici le seul port écouté est le port 80 qui est le port par défau pour le protocole HTTP.  

Maintenant, je vais essayer de relancer le site mais en précisant le chemin d'accès via à la commande ```links http://www.woodytoys.lab/index.index.html```. Cette fois j'ai bien accès a la page. Donc nous pouvons être sur que c'est un problème avec les chemin d'accès.

Nous pouvons voir que sur la tram 6 que nous avons une erreur ```404``` donc nous pouvons remarquer que Apache n'arrive pas à trouver le fichier HTML du site.
## 3. Identification et description du problème
Au début, on aurait pu penser que c'était un problème de Virtual Host de ```www.woodytoys.lab```. Pour vérifier, nous allons accéder au fichier de configuration grâce à la commande ```nano /etc/apache2/sites-avaible/www.woodytoys.lab.conf```.  
```
<VirtualHost *:80>
        ServerName www.woodytoys.lab

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/www
        DirectoryIndex home.html

        ErrorLog ${APACHE_LOG_DIR}/www/error.log
        CustomLog ${APACHE_LOG_DIR}/www/access.log combined
</VirtualHost>
```
Nous pouvons constater que le numéro de port (```80```) est correcte, donc maintenant je vais me pencher sur ma deuxième hypotèse qui était le mauvais référencement de chemin d'accès. Pour cela, je vais aller dans le dossier : ```DocumentRoot``` (```cd /var/www/html/www```).  
Une fois dans le dossier, nous utiliser la commande ```ls``` pour voir les différents fichiers qui se trouve dans le dossier.  
```index.html``` est le seul fichier qui s'y trouve. Mais nous pouvons remarquer qu'il n'y a même pas le fichier ```home.html``` qui était cité dans le configuration du Virtual Host.

## 4. Proposition de solution
Pour règler le problème d'accès au fichier, je vais changer dans la configuration du Virtual Host le ```home.html``` par ```index.html``` car c'est le seul fichier qui était présent dans le ```DocumentRoot```.  
```
<VirtualHost *:80>
        ServerName www.woodytoys.lab

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/www
        DirectoryIndex index.html

        ErrorLog ${APACHE_LOG_DIR}/www/error.log
        CustomLog ${APACHE_LOG_DIR}/www/access.log combined
</VirtualHost>
```
On aurait pu trouver la solution plus tôt car quand j'ai référencé le bon chemin de fichier en mettant ```/index.html```, nous avyons eu accès a la page.  

Pour vérifier si le problème est bien résolu, je vais relancer Apache2 avec la commande ```apache2ctl restart``` et réessayer la commande ```links http://www.woodytoys.lab```.
<img width="1634" height="1158" alt="index" src="https://github.com/user-attachments/assets/9474d21e-99b2-4f74-97d3-3717038509aa" />
Voilà le problème est résolu, nous pouvons avoir accès à la page ```www.woodytoys.lab```