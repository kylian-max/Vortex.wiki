# Routines

La section **Routines** est le cœur quotidien de **Vortex.**. Elle permet de structurer tes habitudes, de suivre ta progression jour après jour et de garder un rythme régulier sans surcharger l'interface.

---

## 1. Accès et apparence

- **Depuis l'accueil Bento** : la carte **Routines** se situe en haut à gauche de la grille centrale (thème lavande pastel en mode clair, violet profond en mode sombre).
- **Éléments affichés sur la carte** :
  - Une icône dédiée aux couleurs d'accent lavande.
  - Un badge de statut qui affiche un résumé rapide de ta progression du jour.
  - Un titre et un sous-titre concis.
- **Navigation** : cliquer sur la carte ouvre la sous-page dédiée aux routines, avec un bouton **Retour** en haut à gauche pour revenir à l'accueil.

---

## 2. Fonctionnalités principales

### Gestion des habitudes
- **Création** : ajoute une nouvelle routine via le bouton d'action principal (lavande).
- **Validation quotidienne** : coche chaque tâche accomplie pour mettre à jour instantanément ton avancement.
- **Organisation** : regroupe et priorise tes tâches récurrentes pour avoir une vue claire de ta journée.

### Suivi et motivation (gamification)
- **Séries (*streaks*)** : chaque jour complété alimente ta série active afin de maintenir ta régularité.
- **Badges de réussite** : des paliers de progression récompensent ta constance sur la durée.
- **Rappels** : support des notifications mobiles pour ne pas oublier tes routines clés.

### Sauvegarde automatique
- Toutes les routines, validations et séries sont enregistrées **localement dans le navigateur** (*localStorage*), sans compte ni serveur requis.
- Les données restent conservées entre deux sessions sur le même appareil.

---

## 3. Détails techniques (interface)

- **Variables CSS dédiées** : `--bg-lavender-soft`, `--border-lavender`, `--accent-lavender` (avec équivalents automatiques sous `body.dark-mode`).
- **Structure HTML** : vue intégrée dans le fichier unique `vortex-app.html` utilisant le conteneur `.sub-view` (en-tête `.sub-header`, bouton `.back-btn`, titre `.sub-title` et bouton `.primary-btn`).
- **Responsive** : mise en page fluide centrée (`max-width: 780px`) adaptée aux écrans mobiles et desktop.
