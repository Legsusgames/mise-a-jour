# Mises à jour de Jarvis

Ce dépôt servira à publier les mises à jour de Jarvis. Le programme vérifie la Release la plus récente et ne télécharge/applique une mise à jour qu'après accord explicite de l'utilisateur.

## État actuel

Le mécanisme de mise à jour n'est pas encore intégré à une version distribuée et testé sur Windows. Ne publiez pas de Release de mise à jour tant que les vérifications ci-dessous ne sont pas terminées.

## Contrat de paquet attendu

- Nom de l'asset de Release : `AssistantVocal-update.zip`
- Archive : `manifest.json`, fichiers applicatifs sous `app/`, plugins sous `plugins/`
- Versions au format `MAJEUR.MINEUR.CORRECTIF`, tag par exemple `v1.11.3`
- Le manifeste contient pour chaque fichier son chemin, sa taille et son SHA-256.
- Ne jamais inclure `zz_diagnostic.py` ni `exemple_plugin.py`.

## Avant la première Release

1. Intégrer et relire le code d'actualisation dans la source de Jarvis 1.11.2.
2. Ajouter `update_manager.py` à la construction PyInstaller et vérifier le chemin réel d'installation utilisé par l'application.
3. Sur Windows, installer une build de test et valider : détection Release, consentement, téléchargement, vérification de l'archive, fermeture, remplacement, rollback en cas d'échec, redémarrage et conservation des données utilisateur.
4. Examiner la sécurité : le SHA-256 du manifeste détecte la corruption mais ne prouve pas l'identité de l'éditeur. Publier uniquement depuis le compte mainteneur et envisager une signature vérifiée avant distribution publique.
5. Après validation, générer l'archive depuis la vraie build Windows avec l'outil de packaging, vérifier son contenu, puis publier une Release taguée avec l'asset exact `AssistantVocal-update.zip`.

Aucune mise à jour n'est publiée par ce README.