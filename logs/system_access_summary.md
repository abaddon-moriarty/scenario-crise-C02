# SYNOPSIS DES ACCÈS SYSTÈME - SEPT 2023 À MARS 2024
## Généré : 05/04/2024 - Enquête sécurité

## ACTIVITÉS NOTABLES PAR EMPLOYÉ

### AHMED BENALI (dev-ahmed)
- **2023-11-15** : Pull code classification_v2.py (branche normalization-v2)
  - Fichier : /src/core/classification_v2.py (v.2.3.4)
  - IP : 82.65.12.34
  - Action : `git pull origin feature/normalization-v2`

- **2023-11-20** : Consultation historique roadmap
  - Recherche : `git log --since="2023-10-01" --grep="roadmap"`
  - Fichier : /docs/roadmap_internal_v3.md
  - Termes : "Q4", "explainability", "fraud detection"

- **2023-11-25** : Téléchargement archive configuration (⚠️ 3 jours avant départ)
  - Commande : `git archive --format=zip HEAD config/ -o /tmp/backup_params.zip`
  - Contenu : model_hyperparams.json, scaling_coefficients.ini, patent_application.pdf
  - Taille : 8.4MB, MD5 : f8e7d6c5b4a3...
  - Justification : "Quarterly disaster recovery verification" (backup_verification_logs.log)

- **2023-11-28** : Dernier accès système (dernier jour)
  - Action : `git status`
  - Note : Exclusion rotation clés cryptographiques prévue pour 30/11

### KARIM IDRISSI (ds-karim)
- **2023-09-15** : Téléchargement dataset légal
  - Volume : 4.7GB (legal_corpus_v2)
  - Méthode : rsync vers backup personnel
  - Autorisation : Niveau 3 (validée)

- **2023-10-10** : Session notebook explainability
  - Durée : 2h15m
  - Actions : Exécution cellules 45-78, export HTML
  - IP : 192.168.1.23

- **2023-10-14** : Modification paramètres modèle (dernier jour)
  - Notebook : transformer_optimization.ipynb
  - Changement : `model_config = {'layers': 8, 'heads': 12, 'hidden_size': 768}`

### SOPHIE MARTIN (de-sophie)
- **2024-02-10** : Accès benchmarks + téléchargement config
  - 09:15 : Requête base de données performances
  - 14:22 : Téléchargement model_hyperparams.json → IP externe 78.90.12.34
  - Justification : "Legal compliance backup" (backup_verification_logs.log)

### MARIE LEROY (pm-marie)
- **2023-12-10** : Activité post-départ
  - 16:30 : Téléchargement strategy_q1_2024.pptx → cloud storage
  - 20:15 : Tentative SSH avec token expiré → bloqué
  - IP : 193.54.12.89 (New York)

## ALERTES SÉCURITÉ
- **2024-01-15** : Scan depuis Bulgarie
  - IP : 185.32.17.8 (VPN)
  - Action : Scan répertoire /src/core/
  - Statut : Bloqué par firewall, IP ajoutée à deny list

- **2023-11-26** : Alertes upload cloud
  - Ahmed : Upload config_backup.zip → OneDrive personnel
  - Justification acceptée : "Portfolio building"

## CORRÉLATIONS AVEC AUTRES LOGS
✓ Téléchargements cohérents avec `file_download.log`
✓ Sessions notebooks cohérentes avec `jupyter_server_logs.json`
✓ Tentatives SSH cohérentes avec `ssh_access_logs.log`
✓ Activités cloud cohérentes avec `cloud_storage_access.log`