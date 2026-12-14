## Q1. Quelle est l’empreinte MD5 de l’exécutable téléchargé ?
**Démarche.** Dans FTK Imager, j’ai parcouru le dossier Downloads de l’utilisateur et repéré un fichier au nom suspect, IMF-Info.pdf.exe, puis calculé son MD5.
**Résultat.** MD5 : 336a7cf476ebc7548c93507339196abb
**Analyse.** La double extension .pdf.exe fait passer un exécutable pour un document, une ruse classique.
**Limite.** Cette empreinte identifie le fichier mais ne prouve pas qu’il est malveillant. Elle pourrait être comparée à une base de réputation, sans y envoyer le fichier.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/ef38d314-6e7b-4f48-9b92-b15589c1e305" />

## Q2. De quelle URL le fichier a-t-il été téléchargé ?
**Hypothèse.** Windows conserve l’origine des fichiers téléchargés dans un flux NTFS nommé Zone.Identifier.
**Démarche.** Dans FTK Imager, j’ai examiné IMF-Info.pdf.exe dans Downloads et ouvert son flux Zone.Identifier.
**Observation.** URL : http://192.168.16.128:8000/IMF-Info.pdf.exe
**Analyse.** Adresse privée, port 8000, protocole http.
**Limites.** Ce flux est écrit par l’application qui télécharge et peut être supprimé ou modifié. Il indique la provenance déclarée, pas ce que contenait le serveur.
**À recouper.** Historique du navigateur, courriels, autres mentions de cette adresse.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/acfce6ce-8c86-4355-a981-717fe66282d6" />


## Q3. Quelle application a servi à télécharger le fichier ?
**Hypothèse.** Le navigateur qui a téléchargé le fichier l’a enregistré dans son historique.
**Démarche.** Présence d’un dossier Edge dans AppData. J’ai exporté le fichier History, puis ouvert la table downloads dans DB Browser for SQLite.
**Preuve.** La table contient une entrée pour IMF-Info.pdf.exe.
**Conclusion.** Le téléchargement a été effectué avec Microsoft Edge.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/b7725655-3028-44b0-8887-dc4d5970db8e" />

## Q4. Quelles adresses IP le courriel mentionne-t-il ?
**Démarche.** Examen de la base du courrier avec CyberChef (extraction des adresses IP), puis lecture du contexte du message pour écarter le bruit.
**Limites.** Le courriel est une déclaration : il n’établit pas que ces serveurs sont compromis. Le contenu extrait d’une base binaire peut être partiel.

## Q5. Quel mot de passe prédéfini le script utilise-t-il ?
**Hypothèse.** L’exécutable contient un script PowerShell encodé, lisible par analyse statique.
**Démarche.** Extraction des chaînes (ASCII et UTF-16), recherche de « powershell », repérage de chaînes en Base64, décodage dans CyberChef .
**Limites.** Analyse statique uniquement : le script n’a pas été exécuté, son comportement réel n’est pas vérifié.
