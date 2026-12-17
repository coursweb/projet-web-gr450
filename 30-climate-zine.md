---
layout: page
title: Climate Zine
permalink: climate-zine.html
---

### Climate Zine

Après les événements météorologiques de l'été 2026, beaucoup souhaitent agir en faveur du climat. Ce projet propose de réaliser un petit magazine d'activisme citoyen au format print et web. Inspiré du *[Whole Earth Catalog](https://fr.wikipedia.org/wiki/Whole_Earth_Catalog)* (magazine de contre-culture américain sorti en 1968), ce "zine" contient: 

* des listes d'organisations et associations actives en suisse romande
* un agenda des prochains événements (manifestations, rencontres, débats, conférences, actions...)
* des ressources pour s'informer
* des compte-rendus
* peut-être même des interviews ou petits articles
* etc. 

Le format papier sera un "zine" format A5, facile à reproduire et diffuser. Le format web sera un site léger, simple et peu gourmand en ressources. Le travail est réalisé par l'ensemble de la classe.

### Document d'organisation

Pour les questions et l'organisation, voir le document Word : [Complément de Brief](https://eduvaud.sharepoint.com/:w:/s/ERACOM_2627_GR450_Teams/cQq-ojGTXjisQpwqK8yoFpsMEgUBH8kzv2oBvTgjaPCJEN5x_g).

### Outil de publication
 
Approche choisie : **Framer**, avec une mise en page ***responsive*** qui fonctionne sur tous les écrans (pas de largeur fixe).
 
- Site : [climate-zine.framer.website](https://climate-zine.framer.website/)
- Nom des pages : `cz-nomdusujet` (p. ex. `cz-scarabee`)
- Liste des pages : [document Excel](https://eduvaud.sharepoint.com/:x:/s/ERACOM_2627_GR450_Teams/cQoKexktC68bR6I6JUkIkMnmEgUBX18FrdiySVZJ8Mumt_U9rA)
- Utilitaire pour assembler les 16 sites en un PDF: [https://github.com/coursweb/climate-zine](https://github.com/coursweb/climate-zine)

### Contraintes à respecter

* Dans chaque site Framer : **Site Settings → General → Custom Code → End of `<body>` tag** :
   ```html
   <script src="https://cours-web.ch/climate-zine/bouton.js" defer></script>
   ```
* Dans chaque site Framer, nommer **zine** (panneau Layers) le cadre qui contient l'article. Seul ce cadre est imprimé : menus, pieds de page, etc. sont ignorés. À défaut, tout le contenu de la page est pris.
* Pour une image sur toute une **double page**, placer dans le cadre **zine** un cadre nommé **zine-double** qui contient l'image (image ou cadre avec un remplissage image). Elle occupe deux pages A5 en vis-à-vis (gauche puis droite), sans marge ; l'image est rognée au format 296 × 210 mm. Prévoir une image d'au moins 3500 px de large. Seule la première image du cadre est utilisée.

## Critères d'évaluation
 
**1. 🛠️ Apprentissage technique – 40 %** : Expérimente, teste, apprend de nouvelles méthodes et manières de faire. Accepte de faire des erreurs. Se confronte aux outils et développe son savoir-faire.
 
**2. 🖼️ Travail visuel – 40 %** : Recherches, tentatives, explorations visuelles riches et diversifiées. Développe son univers visuel et son vocabulaire esthétique, sa curiosité pour les couleurs, la typographie, la mise en page, etc.
 
**3. 💪 Implication – 20 %** : Investissement dans le projet, coordination et communication, attitude proactive. Participe au bon climat de classe par son comportement.
