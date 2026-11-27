# TroubleShooting  DNS -  Situation 3 : 

- Auteur :  Louis Vanlippevelde 
- Date :  27 Novembre 2026
- Usage de l'IA : Correction de l'ortographe (Gemini)

# 1. Bug Report : 

- Retour utilisateur : le directeur se plaint de problèmes de connexion Internet et d'accès aux services de l'entreprise dans l'environnement woodytoys.lab. 

- Il est possible de reproduire le bug sur la simulation GNS3 grâce au commandes suivantes : 
  1. Démarrer tous les appareils sur le réseau. 
  2. Lancer le serveur DHCP en rentrant la commande ```dhcpd``` dans le serveur DHCP. 
  3. Lancer le serveur DNS en rentrant la commande ```named```dans le resolver.
  4. Lancer le serveur SOA en rentrant la commande ```named``` dans le serveur SOA.

Toute l'infrastructure se trouve sur le réseau 192.168.0.0/24

Voici le schéma représentant cette infrastructure : 

<img width="350" height="289" alt="image" src="https://github.com/user-attachments/assets/71b2e068-f033-4e10-96e7-0c3c446a6b29" />

- Pour voir le problème, faire un ping vers woodytoys.lab depuis le pc de la direction. 

# 2. Collecte des symptômes : 

## Couche Réseaux : 

Pour vérifier la connectivité vers Internet on effectue un ping via le pc directeur vers un hôte distant. 

_commande_ : ```ping 8.8.8.8```

- Résultat attendu : 0% de paquet perdu et tous les messages bien reçu : 
- Résultat obtenu : 0% paquet loss et 4 received sur 4 transmitted. 

```root@direction:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=31.6 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=36.1 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=24.0 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=25.1 ms
^C
--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
```
_Conclusion_ : La connectivité IP fonctionne donc bien. 

## Couche Transport : 

Ping vers google.com pour vérifier que le pc et le resolver communique bien ensemble : 

_commande_ : ping google.com 

- Résultat attendu : ping google.com réussi et aucun paquet perdu.
- Résultat obtenu : 0% packet loss et paquets transmis.  

```root@direction:/# ping [www.google.com](https://www.google.com) 
PING [www.google.com](https://www.google.com) (142.251.151.119) 56(84) bytes of data.
64 bytes from 142.251.151.119 (142.251.151.119): icmp_seq=1 ttl=127 time=25.8 ms
64 bytes from 142.251.151.119 (142.251.151.119): icmp_seq=2 ttl=127 time=23.9 ms
64 bytes from 142.251.151.119 (142.251.151.119): icmp_seq=3 ttl=127 time=23.0 ms
64 bytes from 142.251.151.119 (142.251.151.119): icmp_seq=4 ttl=127 time=28.2 ms
^C
--- [www.google.com](https://www.google.com) ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
```

_Conclusion_ : La connectivité entre le pc direction et le resolver fonctionne bien 

## Couche Applicative : 

Étant donné que nous arrivons à atteindre Internet et directement google via le resolver, on va maintenant essayer d'atteindre woodytoys.lab directement via le pc directeur.  

_commande_ : ```ping www.woodytoys.lab```

- Réponse attendue : Pas de paquet perdu et tous les paquets transmis. 
- réponse obtenue : Name or service not known

```root@direction:/# ping www.woodytoys.lab
ping: www.woodytoys.lab: Name or service not known
```

Analysons avec un trace Wireshark pour voir ce qu'il se passe pendant le ping. 

<img width="773" height="459" alt="Capture d&#39;écran 2026-11-27 144214" src="https://github.com/user-attachments/assets/f149e390-c042-4c28-a391-930f85cc216e" />

<img width="236" height="203" alt="image" src="https://github.com/user-attachments/assets/bbf3d406-1c85-4cfc-a2b9-fe2510da73f6" />

Conclusion : On voit ici que le resolver ne parvient pas à trouver la zone woodytoys.lab mais qu'il écoute bien sur le port 53  

Nous allons donc nous pencher sur le SOA pour vérifier que le problème ne viendrait pas de lui grâce à la commande ```nslookup www.woodytoys.lab 192.168.0.3```

- Réponse attendue : On doit obtenir une réponse nous montrant que www.woodytoys.lab se trouve à l'adresse 192.168.0.4 
- Réponse obtenue : on obtient bien l'adresse 192.168.0.4 

```root@direction:/# nslookup www.woodytoys.lab 192.168.0.3
Server:		192.168.0.3
Address:	192.168.0.3#53

Name:	www.woodytoys.lab
Address: 192.168.0.4
```
Conclusion : Le SOA n'est donc pas la cause du problème. 

# 3. Identification et description du problème : 

Étant donné que le SOA fonctionne s'il n'y a pas d'intermédiaire au milieu, le problème pourrait venir de la config de la zone dans le resolver.

Allons vérifier le fichier de config dans le resolver : ```/etc/bind/named.conf``` 

```                              
options {
        directory "/var/cache/bind";
        allow-recursion {
                        192.168.0.0/24;
                        127.0.0.1/32;
        };
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};
```

Nous voyons ici que la zone woodytoys.lab n'est pas encore configurée dans le fichier du resolver 

# 4. Proposition de solution : 

Nous allons donc rajouter la zone manquante à la fin du fichier pour voir si cela règle le problème 

``` 
zone "woodytoys.lab" IN {  
    type forward;  
    forwarders { 192.168.0.3; };  
    forward only;  
};
```

Le ping vers www.woodytoys.lab fonctionne bien : 

```root@direction:/# ping www.woodytoys.lab
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=1 ttl=64 time=7.68 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=2 ttl=64 time=2.36 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=3 ttl=64 time=0.882 ms
^C
--- www.woodytoys.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2005ms
```

Le directeur devrait donc maintenant avoir accès à tous les services de son entreprise et plus aucun problème de connexion internet