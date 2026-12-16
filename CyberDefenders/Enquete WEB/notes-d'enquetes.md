
## Q1 : Adresse IP de l'attaquant
- Réponse : 111.224.250.131
- Serveur : 73.124.22.98 envoie les codes de reponses HTTP à  111.224.250.131
- Preuve 1 : plusieurs tentatives de connexion admin avec des identifiants différents.
- Limite : 4 essais ne suffisent pas à parler de brute force ; origine des identifiants à établir

<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/f10903d7-c69d-446c-bdf7-aa78027ccc31" />

## Q2 : Origine géographique de l'attaquant
- Hypothèse : l'IP 111.224.250.131 est géolocalisable
- Action : interrogation de GEOLOCATION service en ligne 
- Résultat service  : ville Shijiazhuang, pays China.
- Limite : une géolocalisation d'IP indique l'origine réseau, pas la position de la personne (VPN, proxy, machine relais possibles)
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a1ebbdd1-8e19-4064-9729-308c6c5b0b51" />


## Q3 : Script PHP vulnérable
- Hypothèse : injection SQL via un paramètre d'URL
- Action : filtre `ip.src == 111.224.250.131 && http.request.method == GET`, puis recherche de mots-clés SQL dans l'URI
- Preuve 1 (requête) : appels répétés à `search.php` avec des payloads SQL 
- Preuve 2 (réponse) : données de `bookworld_db.books` (id, title) encadrées par deux marqueurs dans la réponse paquet 1658
- Conclusion : script vulnérable = `search.php`
- Cause probable : saisie utilisateur insérée dans la requête SQL sans paramétrage
- Correctif suggéré : requêtes préparées, validation des entrées, compte SQL à droits limités
- Limite : ce paquet prouve l'accès à `books` ; l'étendue exacte reste à établir

<img width="1264" height="1000" alt="image" src="https://github.com/user-attachments/assets/ab2fa8a0-a7e7-48b0-800f-2b311c7ebff9" />


## Q4 : Première tentative d'injection SQL
- Hypothèse : la première requête contenant un payload SQL vers `search.php`
- Action : filtre `ip.src == 111.224.250.131 && http.request.method == GET && http.request.uri contains "search"`, sans filtre sur le code de réponse, trié par paquet puis vérifié par horodatage
- Preuve 1 : paquet n° 357, horodatage 12:03:52, URI complète : GET /search.php?search=book%20and%201=1;%20--%20- HTTP/1.1\r\n
- Preuve 2 : décodage de l'URI : GET /search.php?search=book and 1=1; -- - HTTP/1.1\r\n ; réponse du serveur : 200 ok
- Conclusion : première tentative = paquet   357
- Limite : « tentative » ne dit rien sur le succès ; une capture partielle pourrait cacher un essai plus ancien

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/25519394-55ba-4ea4-9180-ce7dd0d14199" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/5532c2fc-7c39-49b1-9664-97f33fc730aa" />


