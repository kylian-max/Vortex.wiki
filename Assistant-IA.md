# Assistant IA

La partie **IA** de **Vortex.** a vocation à apporter une aide contextuelle et un accompagnement léger autour de tes routines, de tes sessions **Focus** et de ton **Calendrier**, sans alourdir l'expérience autonome de l'application.

---

## 1. Rôle envisagé dans Vortex.

- **Aide à la structuration** : transformer un objectif vague ou une journée chargée en propositions de routines ou de créneaux.
- **Coaching doux** : suggérer des ajustements quand une série (*streak*) est menacée ou qu'un bloc **Focus** s'enchaîne mal avec le calendrier.
- **Synthèse rapide** : résumer l'avancement de la semaine ou identifier les habitudes les plus régulières.

---

## 2. Intégration avec les autres modules

- **Routines** : aide à découper une habitude, proposer des horaires réalistes ou reformuler des libellés courts.
- **Focus & Badges** : recommandation de durées de session adaptées au niveau d'énergie du moment et mise en avant des paliers proches.
- **Calendrier** : repérage des zones libres pour placer une routine ou éviter les chevauchements.

---

## 3. Données, confidentialité et architecture

Comme **Vortex.** repose sur une approche locale et légère, fichier unique, l'ajout d'une IA doit respecter trois principes :

1. **Opt-in explicite** : aucun appel externe ne doit se déclencher en silence ; l'utilisateur choisit quand solliciter l'assistant.
2. **Minimisation du contexte** : n'envoyer que le strict nécessaire (ex. titres de routines ou créneaux anonymisés) plutôt que l'historique complet.
3. **Dégradation gracieuse** : l'application reste pleinement utilisable hors ligne (routines, focus, calendrier, thème clair/sombre) si l'IA est indisponible ou désactivée.
