# Portfolio BTS SIO SISR · Esli (session 2027)

Un seul site, un seul fichier : tout est dans `index.html` (design, fonctionnement et données).
Les « pages » (Accueil, E5, E6, Projets, Veille, Certifications, Contact) s'ouvrent dans la même page, via le menu.

## Ouvrir le site
Ouvre `index.html` dans un navigateur (connexion Internet requise pour Tailwind, les polices et les icônes).
Garde le dossier `assets/` à côté de `index.html` : il contient les PDF et les images.
Pour le publier : dépose `index.html` et `assets/` sur GitHub Pages, Netlify ou tout hébergeur statique.

## Où modifier
Ouvre `index.html` avec un éditeur de texte.
- **Tes données** : le bloc « TES DONNÉES » (objet `CONFIG` : nom, e-mail, LinkedIn, GitHub ; puis `DATA` : expériences, entreprises, parcours, compétences, E5, E6, projets, veille, certifications).
- **Tes textes d'accueil** (profil, motivations, objectifs) : les zones jaunes « à compléter » dans la partie HTML.
- **Couleurs** : variables `:root` en haut de la balise `<style>`.

Tout champ vide s'affiche en jaune « à compléter » : rien n'est inventé.

## Documents à remplacer (même nom de fichier)
- `assets/documents/cv.pdf`
- `assets/documents/tableau-synthese.pdf` (le modèle vierge est fourni, avec `tableau-synthese-vierge.xlsx`)
- `assets/documents/situations-e6/situation-1.pdf` et `situation-2.pdf`
- `assets/documents/projets/projet-a1.pdf` à `projet-a4.pdf`
- `assets/documents/veille/fiches-veille.pdf`
- Certificats : `assets/documents/certifications/`

## Images (facultatives)
Dépose-les dans `assets/images/` avec les noms attendus (voir `DATA`) : `photo-esli.jpg`, `ecole-ingetis.jpg`, `entreprises/*.jpg`, `projets/*`, `e6/*`, `certifications/*`.
Sans image, un visuel de remplacement s'affiche.

## Missions : statuts
Chaque mission a un statut : `realise`, `observe`, `decouvert` ou `confirm` (à confirmer).

## Formulaire de contact
Renseigne `email` (la messagerie s'ouvre avec le message prérempli) ou `formEndpoint` (par exemple Formspree) pour un envoi direct.

## Veille juridique
Les rubriques « obligations » et « recommandations » sont le cadre de référence de chaque thème. Elles ne concluent pas à la conformité d'une actualité : vérifie les textes sur legifrance.gouv.fr, cnil.fr et cyber.gouv.fr, puis rédige ton analyse.
