# Trainings UI

Interface Angular du [projet Spring API REST](../README.md). Elle lit le catalogue du backend, ajuste les quantités du panier selon le stock affiché et calcule le total. Le panier reste en mémoire dans la page.

## Développement

Démarrez PostgreSQL et le backend en suivant les [instructions du projet](../README.md#lancer-le-projet), puis exécutez ces commandes depuis `trainings-ui` :

```bash
npm ci
npm start
```

Ouvrez `http://localhost:4200`. Le service Angular utilise `http://localhost:8080/api/trainings`.

## Build et tests

```bash
npm run build
npm test
```

La suite Vitest contient des tests de démarrage issus du squelette Angular. Le test du titre attend encore le titre initial du squelette et ne valide pas l’interface actuelle.
