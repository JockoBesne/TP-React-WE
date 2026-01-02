
# TP React — Liste de bières

Ce dépôt contient l'implémentation du TP React (TypeScript) réalisé pour ce tp. Le but de celui-ci est de comprendre la notion de composants, l'utilisation de TypeScript, et le routage avec `react-router-dom`.

**Auteurs**

- Jaffré Paul
- Vascu Andrei

**Résumé**

L'application permet de gérer une liste de bières : affichage, ajout, et suppression des bières. Une page `À propos` présente les auteurs. L'interface utilise des composants React en TypeScript et un routeur simple.

**Fichiers importants**

- `src/components/Beer.tsx` — composant affichant une bière et son bouton de suppression.
- `src/components/BeerList.tsx` — gestion de l'état local (tableau d'objets `{id,name}`), ajout et suppression.
- `src/components/About.tsx` — page À propos avec les noms des auteurs.
- `src/App.tsx` — bannière, navigation et routes (`/` et `/about`).
- `src/App.css` — styles principaux (bannière, liste, boutons, carte À propos).

**Comment lancer**

Ouvrir un terminal dans le dossier `tpreact` et exécuter :


Set-Location 'C:\Users\paulj\OneDrive\Bureau\FACINFO\M1\WE\tpreact'
npm install
npm start


Puis ouvrir `http://localhost:3000` dans un navigateur.

**Ce que nous avons fait**

- Création de composants en TypeScript (fonctionnels).
- Utilisation d'un état local (`useState`) pour stocker la liste de bières.
- Passage de propriétés entre composants (`BeerList` → `Beer`).
- Utilisation d'identifiants stables (`id`) pour chaque bière afin d'éviter les problèmes liés à `key` et à la suppression.
- Ajout d'un routeur simple (`react-router-dom`) et d'une page `À propos`.
- Amélioration de l'interface : bannière, styles pour la liste et la page À propos.

**Décisions techniques / remarques**

- Pour la suppression, nous utilisons `id` stable (pas l'index) et `setBeers(prev => prev.filter(b => b.id !== id))` car lorsque nous utilisions l'index cela supprimait le dernier élément de la liste alors que le bouton retirer n'y était pas associé.
- L'id est généré simplement par `Date.now() + random`.
- `react-router-dom` est utilisé pour router les pages; `NavLink` permet de styliser l'onglet actif.

**Améliorations possibles**

- Persistance (localStorage ou backend) pour conserver la liste après rechargement.
- Tests unitaires pour `BeerList` (ajout/suppression).

*** Fin du README ***
