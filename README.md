# Constellation — planche systémique numérique

<img src="logo-iagora.png" alt="IAgora" width="120" align="right">

**Constellation** est une planche systémique en ligne pour les coachs, consultants, thérapeutes formés et formateurs : constellations **familiales**, **organisationnelles** et **structurelles** (tétralemme, problème / objectif), en séance au cabinet ou en visio par partage d'écran.

Créé par **Jean-François Thiriet** — [www.jfthiriet.fr](https://www.jfthiriet.fr) — IAgora.

👉 **Utiliser l'application : https://cgjung25.github.io/constellation/**

---

## Ce qu'elle fait

- **Préparer la séance** : contexte (Famille, Organisation, Décision, Libre), modèle de départ, question du client, objectif, et case « cadre expliqué et accepté » obligatoire.
- **La planche** : figures vues de dessus avec un « nez » qui montre l'orientation ; déplacer en glissant, tourner avec la poignée ; Focus, adultes, enfants, éléments abstraits, groupes ; anneau « hors du système ».
- **Se mettre à la place d'une figure** : la planche pivote, ce qui est hors de son champ s'estompe ; « Je vois / Derrière moi / Le plus proche ».
- **Trois modes** : Facilitateur (tout), Client (la planche seule, rassurante), Présentation (plein écran pour la visio).
- **La mémoire du chemin** : figer les étapes (image initiale, interventions, image de solution), **lire le chemin** en animation, **comparer** avec l'image initiale.
- **Le guide du facilitateur** : questions par étape, phrases de résolution par contexte (modifiables), journal horodaté, ressentis notés par figure et par étape, observations factuelles (désactivées par défaut, posées en questions).
- **Revenir en arrière / Rétablir** illimités (Ctrl/⌘ + Z, Ctrl/⌘ + Maj + Z), en mode Facilitateur et Client.
- **Effacer à tout moment** : une figure (badge ×, touche Suppr), une étape, la séance entière, ou toutes les séances de l'appareil — avec confirmation pour ce qui est définitif.
- **Exporter** : fichier de séance (.json), version anonymisée, image de l'étape (.png), compte rendu imprimable / PDF. **Importer** un fichier de séance.
- **Accessible** : utilisable entièrement au clavier, description de la planche pour lecteur d'écran, respect du réglage « réduire les animations ».

## Confidentialité

- **Aucune donnée ne quitte votre appareil.** Pas de compte, pas de serveur, pas de traceur, pas de police ou de script externe.
- Les séances sont enregistrées dans le stockage local du navigateur (`localStorage`). Elles peuvent être effacées à tout moment depuis l'application.
- Le stockage du navigateur peut être vidé par celui-ci : **exportez** les séances que vous voulez garder.

## Cadre éthique

Constellation est un **outil d'accompagnement**. Ce n'est ni un dispositif médical ni une thérapie en soi. L'application **n'interprète jamais** une constellation et n'affirme rien sur la famille ou le système réel : elle montre des distances et des regards, et pose des questions. Le cadre est posé par le facilitateur, qui reste responsable de sa pratique.

## L'installer comme une application

L'application fonctionne **hors ligne** après la première visite.

- **Ordinateur (Chrome, Edge)** : ouvrir le lien, puis l'icône « Installer » dans la barre d'adresse.
- **iPad / iPhone (Safari)** : Partager → « Sur l'écran d'accueil ».
- **Android (Chrome)** : menu ⋮ → « Installer l'application ».

## Raccourcis clavier

| Touche | Action |
|---|---|
| Tab | choisir une figure |
| Flèches (Alt : finement) | déplacer |
| `[` et `]` | tourner de 15° |
| Suppr / Retour arrière | retirer la figure de l'étape |
| Entrée | renommer |
| Ctrl/⌘ + Z | revenir en arrière |
| Ctrl/⌘ + Maj + Z | rétablir |
| Échap | quitter la vue « à la place de » |

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | toute l'application (HTML, CSS, JavaScript, sans dépendance) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | installation et fonctionnement hors ligne |
| `docs/cahier-des-charges.md` | étude de marché, techniques de base, cahier des charges et prompt de création |

Pour l'utiliser localement : télécharger le dépôt et ouvrir `index.html` dans un navigateur (le mode hors ligne complet demande une adresse `http(s)`).

## Licence

Code sous licence MIT — voir [LICENSE](LICENSE). Le logo IAgora et le nom IAgora restent la propriété de leur titulaire et ne sont pas couverts par cette licence.

© 2026 Jean-François Thiriet — [www.jfthiriet.fr](https://www.jfthiriet.fr)
