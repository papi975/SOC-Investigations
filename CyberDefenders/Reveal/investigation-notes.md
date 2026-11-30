# CyberDefenders - Reveal (Memory Forensics)

## 1. Contexte et Identification du Système
* **Artefact analysé :** `192-Reveal.dmp` (1.5 Go - Windows Crash Dump 64-bit)
* **Système d'exploitation :** Windows 10 Build `19041.1.amd64fre.vb_release.1912` (x64)
* **Heure de capture (`SystemTime`) :** `2024-07-15 07:00:08 UTC`
* **Note méthodologique (Troubleshooting) :** Les plugins de parcours de liste chaînée de Volatility 3 (`windows.pslist`, `windows.pstree`, `windows.psscan`) retournant des tables vides sur la couche `WindowsCrashDump64Layer`, l'analyse a été pivotée vers l'extraction des chaînes mémoire UTF-16LE (`strings -el`) et ASCII afin d'inspecter directement les blocs d'environnement de processus (PEB) et lignes de commande.

---

## 2. Étape 1 : Identification du processus malveillant
* **Question :** Quel processus est responsable de l'activité suspecte ?
* **Méthode :** Extraction des chaînes Unicode (`strings -el 192-Reveal.dmp`) et filtrage des interpréteurs de commandes et utilitaires natifs Windows (LOLBins).
* **Preuve identifiée :** Exécution suspecte de **`powershell.exe`** avec des arguments d'obfuscation/furtivité et d'appel réseau.
* **Analyse SOC :** L'utilisation de PowerShell comme vecteur d'exécution initial permet à l'attaquant de lancer des commandes directement en mémoire (fileless) sans écrire de binaire malveillant sur le disque dès la première étape.
