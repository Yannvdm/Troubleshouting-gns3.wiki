# Identification du problème
Lorsque que l'on ping du post de direction vers www.google.com, nous ne recevons aucune réponse du résolveur :  
**_ping: google.com: Temporary failure in name resolution_**
![image](https://github.com/user-attachments/assets/b35fb604-0f0d-4dfe-a822-e39a24a582b1)


# Collecte des symptômes
Trace wireshark entre le switch et le résolveur
![image](https://github.com/user-attachments/assets/b4780d22-9745-4457-89ee-60262a00b11b)

On peut y voir que le résolveur `192.168.0.2` **refuse** la requête DNS du client `192.168.0.11` ce qui indique un problème sur le résolveur même


# Description du problème 
Si sur la trace wire sharck il est clairement mis que le résolveur a refusé de traiter la demande du client, c'est que le résolveur est mal configuré

On peut voir dans le fichier named.conf du résolveur que la plage ip est erronée, elle devrait commencer à 192.168.0.0 et non 192.168.1.0
![image](https://github.com/user-attachments/assets/b9720505-43ce-4b8a-a333-40ff096f1ecd)

# Proposition de solution 
On remplace dans allow-recursion la valeur correcte 192.168.0.0 pour avoir la bonne plage d'adresses

On teste ensuite de nouveau avec la commande ping, cela fonctionne
![image](https://github.com/user-attachments/assets/dd742507-d4e8-407a-8f1f-81df87174b26)
