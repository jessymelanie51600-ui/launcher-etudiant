# Launcher étudiant : version web (MVP)

Application web installable sur téléphone (PWA). Elle fonctionne hors ligne après le premier chargement.

## Ce que fait cette version

- **Accueil** : prochain cours, devoirs à rendre, mode concentration (25 min).
- **Devoirs** : ajouter, cocher, supprimer. Triés par date limite.
- **Agenda** : importer un fichier `.ics` (exporté depuis l'ENT ou un calendrier).
- Données stockées sur l'appareil (aucun compte, aucun serveur).

## Ce que cette version ne fait pas

- Ce n'est pas un launcher système Android : elle ne remplace pas l'écran d'accueil du téléphone.
- Pas de synchronisation entre appareils, pas de notes ni de budget pour l'instant.

## Tester en local

Ouvrir `index.html` dans un navigateur suffit pour la plupart des fonctions.
Le mode hors ligne (service worker) demande un serveur local ; pour cela, dans le dossier du projet :

```powershell
python -m http.server 8000
```

puis ouvrir http://localhost:8000.

## Publier gratuitement (GitHub Pages)

1. Créer un compte sur github.com (gratuit).
2. Créer un dépôt public, par exemple `launcher-etudiant`, et y déposer tous les fichiers de ce dossier.
3. Dans le dépôt : Settings > Pages > Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
4. L'application est alors disponible à `https://<ton-pseudo>.github.io/launcher-etudiant/`.
5. Sur téléphone : ouvrir ce lien dans le navigateur, puis « Ajouter à l'écran d'accueil ».

## Points à vérifier

- Les heures d'un fichier `.ics` avec fuseau horaire sont lues dans le fuseau du téléphone. Vérifier les horaires après le premier import.
- Les données restent sur l'appareil : si l'utilisateur efface les données du navigateur, il perd ses devoirs.
