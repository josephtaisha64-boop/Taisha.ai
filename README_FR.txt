TAÏSHA AI — projet Android de départ

Ce projet transforme le prototype HTML en application Android installable.
Il contient actuellement l'interface de démonstration : les réponses sont encore pré-écrites.
La connexion à Groq n'est PAS activée.

IMPORTANT — sécurité Groq
Ne jamais placer une clé API Groq dans index.html ou dans l'APK. Une vraie connexion
nécessite un petit serveur intermédiaire sécurisé. La clé doit être conservée côté serveur.
Le compte Groq et la configuration doivent être gérés par un adulte autorisé.

Construction de l'APK
Le dossier .github/workflows contient une automatisation GitHub Actions.
Après avoir créé un dépôt GitHub et téléversé les fichiers du projet sur la branche main,
ouvrir l'onglet Actions, choisir « Build TAISHA AI APK », puis « Run workflow ».
Quand le travail est terminé, ouvrir l'exécution et télécharger l'artefact
« TAISHA-AI-debug-APK ». Extraire le fichier app-debug.apk sur Android pour l'installer.

Cette version est un APK de test (debug), pas une version publiée sur Play Store.
Pour partager publiquement une version stable, il faudra générer une version signée.
