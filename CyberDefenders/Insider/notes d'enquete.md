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


## Q3. Quel fichier a été téléchargé ?
**Hypothèse.** Un outil téléchargé devrait se trouver dans le dossier des téléchargements de l’utilisateur.
**Démarche.** J’ai examiné le dossier des téléchargements du compte root.
**Observation.** Fichier trouvé : mimikatz_trunk.zip
**Limite.** Sa présence ne prouve pas qu’il a été ouvert ou exécuté.

## Q4. Quel fichier « super secret » a été créé ?
**Hypothèse.** La création du fichier a pu laisser une trace dans l’historique des commandes.
**Démarche.** J’ai consulté le fichier .bash_history.
**Observation.** Une commande touch vise /root/Desktop/SuperSecretFile.txt.
**Conclusion.** Une commande de création de ce fichier a été saisie depuis le compte root.
**Limites.** L’historique ne prouve ni la réussite de la commande ni l’identité de la personne au clavier, et il n’est généralement pas horodaté. touch sur un fichier existant ne fait que mettre à jour ses dates.
<img width="1919" height="1077" alt="image" src="https://github.com/user-attachments/assets/2636e651-b740-4596-8986-e07189df91f8" />

## Q5. Quel programme a été utilisé sur le fichier ?
**Démarche.** J’ai recherché dans .bash_history la commande visant ce fichier.
**Observation.** Le programme est binwalk. Commande exacte : binwalk didyouthinkwedmakeiteasy.jpg 
**Rôle de l’outil.** binwalk repère, et peut extraire, des données incluses dans un fichier.
**Hypothèse.** L’utilisateur cherchait peut-être un contenu caché.
**Limites.** L’historique ne montre ni le résultat de la commande ni l’intention.
**Pistes.** Examiner le fichier visé et chercher un éventuel dossier d’extraction.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2a3e61af-732b-4428-81d1-8a1da0cda04b" />

## Q6. Quel est le troisième objectif de la checklist ?
**Observation.** Une checklist présente sur le bureau indique comme troisième objectif : « profit ».
**Limite.** Elle suggère une intention, mais ne prouve ni son auteur ni un passage à l’acte.

## Q7. Combien de fois Apache a-t-il été exécuté ?
**Observation.** access.log est vide. État de error.log : vide 
**Conclusion.** Aucune trace d’exécution relevée dans les journaux examinés (réponse : 0).
**Limite.** Des journaux vides peuvent aussi avoir été effacés.


## Q8. Quel fichier prouve une attaque contre une autre machine ?
**Piste examinée.** Script firstscript_fixed, dans Documents.
**Observation.** Il affiche le dossier courant, la route par défaut et les connexions réseau filtrées sur « 80 ». Il se termine par un message mentionnant « Young ».
**Conclusion.** Piste écartée pour la Q8 : aucune commande ne vise une autre machine.
**Preuve retenue.** Image irZLAohL.jpeg
**Observation.** Un terminal administrateur est ouvert, avec la commande « aylmao.exe run ».
**Déduction.** Le .exe indique un système Windows, différent du Kali analysé. Il s’agit vraisemblablement de l’écran d’une autre machine.
**Limites.** L’image seule n’établit ni l’auteur de la commande, ni la date, ni l’absence d’autorisation.
**À recouper.** 22/03/2019 05:39:18
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e92161eb-c80a-4a53-a82c-761ffd20331b" />


## Q9. De qui Karen se moque-t-elle ?
**Preuve.** Dernière ligne du script firstscript_fixed, dans Documents.
**Observation.** « Heck yeah! I can write bash too Young »
**Conclusion.** Le message vise une personne nommée Young.
**Limite.** Le script n’indique pas à lui seul qui l’a écrit.

## Q10. Quel utilisateur a exécuté su pour obtenir root ?
**Source.** /var/log/auth.log
**Observation.** Le compte postgres passe à root avec su. Date et heure : 11:26:22
**Analyse.** Il est inhabituel qu’un compte de service obtienne les droits root.
**Limite.** Le journal identifie un compte, pas la personne qui l’utilisait.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/4b3dc475-32f3-47b8-b2c9-e3607339e804" />

## Q11. D’après l’historique, quel est le répertoire de travail courant ?
**Source.** .bash_history
**Démarche.** J’ai suivi les changements de dossier (commandes cd) dans l’ordre.
**Conclusion.** /root/Documents/myfirsthack/
**Limite.** C’est une reconstitution : l’historique n’est généralement pas horodaté et peut mélanger plusieurs sessions ou être incomplet.
