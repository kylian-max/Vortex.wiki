# Les Paramètres

La page **Paramètres** de **Vortex.** centralise l'apparence de l'application (modes clair et sombre), l'ergonomie générale et, le cas échéant, la configuration des clés d'API pour les fonctions externes (comme l'IA).

---

## 1. Accès et navigation

- **Depuis l'accueil Bento** : le bouton carré des paramètres se situe en haut à droite, aux accents bleu ciel.
- **Retour** : la vue dédiée conserve un accès rapide pour revenir à l'accueil sans perte de contexte.

---

## 2. Mode clair et mode sombre

**Vortex.** repose sur des variables CSS sémantiques afin de basculer proprement entre les deux thèmes :

- **Mode clair** : fond très clair, surfaces blanches, accents lavande et bleu ciel.
- **Mode sombre** : fond ardoise, cartes sombres, contrastes ajustés et ombres renforcées pour réduire la fatigue visuelle.
- **Transitions** : les changements de fond et de couleur sont adoucis et les zones sûres mobiles restent respectées.

---

## 3. Clés d'API et sécurité

Si tu relies **Vortex.** à un service externe (assistant IA, synchronisation, etc.), la gestion de la clé d'API doit suivre ces règles :

1. **Jamais de clé en dur dans GitHub** : ne commite jamais de clé privée ou de jeton dans **Vortex** ou dans un dépôt public.
2. **Stockage local explicite** : pour un prototype monopage, préfère un champ de saisie dans **Paramètres** enregistré uniquement dans le navigateur (*localStorage*) avec un bouton de suppression/réinitialisation.
3. **Proxy ou backend recommandé** : en production, fais transiter les requêtes par un serveur/worker intermédiaire afin de garder les secrets hors du client.
4. **Contrôle des droits** : utilise des clés limitées (quotas, restrictions de domaine/HTTP referrer) et prévois un message clair en cas de clé absente ou invalide.

---

## 4. Autres réglages utiles

- **Persistance & export** : vérifier l'état de la sauvegarde locale (*localStorage*) et prévoir un export/import JSON pour éviter toute perte lors d'un changement d'appareil ou de navigateur.
- **Notifications** : gestion des autorisations de rappels mobiles pour les routines et sessions **Focus**.
- **Réinitialisation** : option de remise à zéro séparée entre l'apparence, les données et les clés d'API.
