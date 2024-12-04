# Identification du problème
Lorsque l'on tente de faire un ping vers www.google.com, tout fonctionne correctement mais lorsque l'on fait la meme chose pour woodytoys.lab, la zone est inatteignable 

![image](https://github.com/user-attachments/assets/0766c3d2-cbac-419c-a406-3b328098b655)


Si l'on analyse la trace wireshark prise au lien du pc direction, celle-ci montre que lorsque le poste de direction 192.168.0.10 effectue une requête DNS au résolveur, celui ci répond que woodytoys.lab n'exsite pas, il n'a donc pas connaissance de la zone

![image](https://github.com/user-attachments/assets/9ea72820-fc39-4ff9-8c32-5e0433d69b9b)

Après avoir fait un `named-checkconf` nous pouvons voir où se situe l'erreur dans le fichier, il s'avère qu'il manque le paramètre `forwards only;` dans chacune des zones
![image](https://github.com/user-attachments/assets/8aead1aa-9701-4883-8c91-4d3bca2ddd60)

```
zone "woodytoys.lab" IN {
	type forward;
        forwards only;               <---- manquant 
	forwarders{192.168.0.3;};
};

zone "0.168.192.in-addr.arpa" IN {
        type forward;
        forwards only;               <---- manquant 
        forwarders{192.168.0.3;};
};
```

## Problème principal

En recommençant l'étape précédente avec ping woodytoys.lab après avoir rajouté `forward only;` dans chaque zone, le ping ne fonctionne toujours pas

# Collecte des symptômes

Sur la trace wireshark nous avons une erreur différente, il est marqué sur la trame de retour vers le client qu'il y un problème de serveur

![image](https://github.com/user-attachments/assets/7880d3bc-fe23-4f91-ba99-27e7544e781d)

On effectue alors depuis le poste de direction un dig vers le SOA pour vérifier l'état de celui-ci, les requêtes se font refuser, donc le serveur fonctionne mais quelque chose ne va pas dans la configuration
![image](https://github.com/user-attachments/assets/e351d412-223e-46be-bf74-1e212a8922de)

Pour voir quel est le problème plus précisément, je fais un netstat -lntpu sur la console SOA
![image](https://github.com/user-attachments/assets/e3c145fb-b719-41f3-a402-2771265549cc)

On peut y voir que le SOA n'écoute que sa loopback 127.0.0.1, on peut en déduire qu'il y a un erreur dans la configuration du SOA sur les listen ports

Nous testons un dig directement sur le SOA avec son adresse loopback pour confirmer que celle-ci fonctionne correctement
```
root@soa:/# dig @127.0.0.1 www.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @127.0.0.1 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 60676
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: e77407215f0064ee01000000675074a74ec3d557c8b6122d (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 0 msec
;; SERVER: 127.0.0.1#53(127.0.0.1) (UDP)
;; WHEN: Wed Dec 04 15:26:31 UTC 2024
;; MSG SIZE  rcvd: 90
```
On voit qu'avec cette adresse le dig nous répond sans erreur ce qui nous prouve que le listen-on est mal configuré

# Description du problème 

On peut observer dans le fichier `named.conf` du SOA que le `listen-on` n'est configuré que en loopback, il n'écoute donc pas les requêtes extérieures
Il y a aussi un problème au niveau
Il faut aussi modifier modifier le `allow-query` en ajoutant à l'adresse 127.0.0.1 le /32 qui sinon créer des perturbations


![image](https://github.com/user-attachments/assets/f13a6f3d-8e76-48eb-989c-c87a023ca640)



# Proposition de solution 

Corriger le fichier `named.conf` avec les données correctes
```
options {
        directory "/var/cache/bind";
        allow-recursion {
	none;
        };
	recursion no;
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
	allow-query {127.0.0.1/32; 192.168.0.0/24;};
};
```

Et le problème est corrigé

![image](https://github.com/user-attachments/assets/55d5de65-fba2-44e7-a478-6ed485b68be2)


