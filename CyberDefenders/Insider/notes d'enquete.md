# Notes d’enquête : lab Insider

## Q1. Quelle distribution Linux est utilisée ?

**Hypothèse.** L’installation d’un système laisse généralement des traces dans les journaux. J’ai donc cherché dans `/var/log` des fichiers décrivant la distribution installée.

**Démarche.** Dans FTK Imager, j’ai parcouru `var`, puis `log`, puis `installer`, où se trouve le fichier `lsb-release`.

**Observation.** Le fichier `/var/log/installer/lsb-release` désigne la distribution Kali.

![Q1 : contenu de lsb-release](screenshots/q1.png)

**Conclusion.** La machine de Karen a été installée avec Kali Linux, une distribution orientée vers les tests d’intrusion. Sa présence ne prouve pas à elle seule une activité illégale.

**Limite.** Ce fichier se trouve dans les journaux d’installation : il décrit le système au moment où il a été installé.

**Recoupement à faire (`/boot`).** _à compléter_

## Q2. Quelle est l’empreinte MD5 du fichier access.log d’Apache ?

**Hypothèse.** Si un serveur web Apache a été utilisé, les requêtes reçues devraient apparaître dans son journal d’accès.

**Démarche.** J’ai récupéré le dossier `apache2` situé dans `/var/log`, puis repéré le fichier `access.log`. J’ai ensuite utilisé VirusTotal pour obtenir son MD5.
 <img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/251e14cf-dc37-4400-94b8-babb0e105681" />


**MD5.** d41d8cd98f00b204e9800998ecf8427e

**Vérification en local (FTK Imager).** <img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/bd15c396-3ffc-41fc-93e6-f4517f467c48" />



**Interprétation.** Ce fichier est vide donc il ne contient aucune requete mais il ne prouve pas qu'il n' y a jamais eu d'activite .

**Retour sur la méthode.** Envoyer une preuve à un service en ligne peut la divulguer à des tiers. À l’avenir, je calcule les empreintes en local.
