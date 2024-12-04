# Identification du problème
Lorsque l'on effectue un ping sur woodytoys.lab, on recoit la réponse `ping: woodytoys.lab: Name or service not known`

# Collecte des symptômes

En regardant la trace wireshark située au lien du pc direction, on peut y voir que le résolveur renvoie comme information qu'il ne connait pas la zone woodytoys.lab

![image](https://github.com/user-attachments/assets/e4d62312-422f-472c-8394-35602b47a99e)

Pour vérifier qu'il n'y ai pas de problème au niveau du SOA, je fais un dig depuis le poste de direction vers le SOA

![image](https://github.com/user-attachments/assets/aec80f2e-9b9b-46e6-ac68-6dccb4c3083d)

Nous avons une réponse sans erreur ce qui veut dire que le SOA fonctionne normalement et est en connaissance de `www.woodytoys.lab`, ce qui nous indique que le résolveur est probablement la cause du problème


# Description du problème 
Grace à la trace wireshark qui nous dit que le résolveur ne connait pas `www.woodytoys.lab`, on sait qu'il y a donc une erreur ou un oubli de configuration dans le fichier named du résolveur.
En allant dans le fichier `named.conf` on peut voir que les zones n'ont pas été configurées 

![image](https://github.com/user-attachments/assets/0e916bc1-d436-45bd-8871-cb2d27b18f6e)


# Proposition de solution

En réinsérant les zones correctement, le problème est résolu 

![image](https://github.com/user-attachments/assets/5088e99b-64a2-4e1c-a45b-5105d042a79c)

![image](https://github.com/user-attachments/assets/1324cce5-f8ff-4115-8bda-265fa131a27d)

![image](https://github.com/user-attachments/assets/0e67a3ce-6b86-4afb-b670-b61ab686578e)
