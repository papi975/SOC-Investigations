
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

## Q5 : URI utilisée pour lire les bases de données
- Hypothèse : l'attaquant énumère les bases via le catalogue système (colonne `schema_name`)
- Action : filtre `ip.src == 111.224.250.131 && http.request.uri contains "schema_name"`, puis lecture de la réponse via `tcp.stream`
- Preuve 1 (requête) : paquet n° 1520, URI complète décodée : /search.php?search=book' UNION ALL SELECT NULL,CONCAT(0x7178766271,JSON_ARRAYAGG(CONCAT_WS(0x7a76676a636b,schema_name)),0x7176706a71) FROM INFORMATION_SCHEMA.SCHEMATA-- -
- Limite : sqlmap envoie des variantes ; seule la réponse prouve laquelle a fonctionné
<img width="1918" height="1079" alt="image" src="https://github.com/user-attachments/assets/0efb9194-ebd6-406c-b2c5-282580547f8c" />

## Q6 : Table contenant les données des utilisateurs du site
- Hypothèse : après l'énumération des bases, l'attaquant a listé puis lu les tables de `bookworld_db`
- Action 1 : filtre `ip.src == 111.224.250.131 && http.request.uri contains "INFORMATION_SCHEMA.TABLES"` (liste des tables, nom de la base obtenu en décodant l'URI)
- Action 2 : filtre `ip.src == 111.224.250.131 && http.request.uri contains "bookworld_db.customers"`, puis décodage du contenu entre les deux marqueurs dans les réponses
- Preuve 1 : requête sur `INFORMATION_SCHEMA.TABLES`, paquet n° 426 ; tables listées : admin , customers , books
- Preuve 2 : requêtes sur `bookworld_db.customers`, paquet n° 1622 ; catégories de champs exposés : id prenom nom adresse 
- Alternative écartée : table `admin` (comptes de gestion, pas les utilisateurs du site) ; lue par l'attaquant ? non
- Conclusion : table = `customers`
- Impact : données clients extraites  ; notification CNIL sous 72 h à envisager (à vérifier sur le site de la CNIL)
- Limite : l'extraction est prouvée pour le contenu retrouvé dans la capture ; l'étendue réelle dépend de la complétude de la capture

<img width="1277" height="939" alt="image" src="https://github.com/user-attachments/assets/8cc67c51-8f79-4598-9fe0-f4d3d959b104" />

## Q7 : Répertoire découvert par l'attaquant
- Hypothèse : énumération de répertoires avec un outil automatisé, puis accès au répertoire découvert
- Action : filtre `ip.src == 111.224.250.131 && http.request.method == GET`, rafale repérée de 12:12:20 à 12:12:58 (UTC, à confirmer) ; filtre `http.request.uri contains "/admin"` pour la réponse
- Preuve 1 (outil) : User-Agent gobuster, 38 secondes d'énumération, chemins testés en rafale
- Preuve 2 (découverte) : requête du scan vers `/admin`,  code 302 
- Chronologie : scan 12:12:20 à 12:12:58 ; 4 tentatives de connexion ratées ; lecture de la table `admin` ; connexion réussie à 12:17:35
- Conclusion : répertoire découvert = `/admin`
- Limite : l'horodatage dépend du fuseau d'affichage ; le contenu de `/admin` reste à analyser (Q8)

## Q8 : Identifiants utilisés par l'attaquant
- Hypothèse : la tentative réussie est la dernière avant l'accès à `admin/index.php`, avec une réponse `302`
- Action : filtre `ip.src == 111.224.250.131 && http.request.method == POST`, puis tri par page de connexion ; lecture des champs *HTML Form URL Encoded* ; comparaison des 5 réponses
- Preuve 1 (requête) : identifiants = admin / admin123! (en réel : à masquer dans le rapport)
- Preuve 2 (réponse) : code `302`, en-tête `Location` : index.php
- Impact : compte administrateur compromis ; connexion en clair (HTTP) ; réutilisation possible des identifiants ailleurs
- Limite : un `302` seul ne prouve pas la réussite ; seuls `Location` et l'usage du cookie la prouvent

## Q9 : Script malveillant téléversé
- Hypothèse : l'attaquant a déposé un script PHP de reverse shell via l'espace d'administration
- Action : filtre `ip.src == 111.224.250.131 && http.request.method == POST && http.request.uri contains "admin"` (upload), `http.request.uri contains "/admin/uploads"` (accès), puis `ip.addr == 111.224.250.131 && tcp.port == 443` (connexion retour)
- Preuve 1 (upload) : requête paquet n° 88757, champ `filename=` : NVri2vhp.php ; réponse du serveur :  code 200
- Preuve 2 (contenu) : code PHP qui lance `bash -i` redirigé vers `/dev/tcp/<IP attaquant>/443`
- Preuve 3 (existence) : GET vers `/admin/uploads/NVri2vhp.php`, code 500 (pas de 404 : le fichier existe)
- Alternative écartée : simple erreur de serveur sans exécution ; fichier légitime
- Conclusion : script malveillant = `NVri2vhp.php` (reverse shell)
- Impact : exécution de commandes sur le serveur, contrôle étendu possible
- Limite : un 200 ou un 500 ne prouvent pas l'exécution ; seule la connexion retour observée le fait
