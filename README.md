# La Laverie des Animaux — site statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 1848_animaux_Png »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/1848_animaux_Png/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 1 · sous-dossiers (non versionnés) : 6 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Galerie statique **100 % hors-ligne** (HTML/CSS/JS pur, sans framework) générée à partir du
dossier de médias. Thème visuel **022 — Grande laverie automatique rétro propre** (turquoise
lessive, blanc, orange, inox, bleu denim ; motifs de hublots circulaires).

S'ouvre par double-clic, fonctionne depuis le disque (`file://`), sans aucun accès Internet.

---

## 1. Ouverture locale

1. Double-cliquez sur **`index.html`** à la racine du dossier.
2. La page d'accueil s'ouvre dans votre navigateur (Chrome, Firefox ou Edge récent).
3. Naviguez par les tuiles ; tout est en chemins relatifs, rien à installer.

Aucun serveur n'est nécessaire. Les ressources externes (voir §5) ne sont qu'un *bonus* :
si Internet est absent, elles échouent silencieusement et la page reste entièrement
fonctionnelle grâce au CSS et au JS **inlinés dans chaque page**.

---

## 2. Structure du site

```
1848_animaux_Png/
├── index.html                      ← accueil racine (8 tuiles : 6 séries + musique + hub)
├── README.md                       ← ce fichier
├── image/
│   ├── index.html                  ← hub « Galerie Animaux » (6 séries)
│   ├── 0300_Animaux/
│   │   ├── index.html              ← page 1 (50 images)
│   │   └── page-2.html … page-6.html   (300 images → 6 pages de 50)
│   ├── 0600_Animaux/  index.html + page-2..6   (300 images)
│   ├── 0900_Animaux/  index.html + page-2..6   (300 images)
│   ├── 1200_Animaux/  index.html + page-2..6   (300 images)
│   ├── 1500_Animaux/  index.html + page-2..6   (300 images)
│   └── 1848_Animaux/  index.html + page-2..7   (346 images → 7 pages)
└── musique/
    └── index.html                  ← lecteur 7 morceaux MP3 (aussi ouvert en pop-up)
```

Total : **40 pages HTML**.

---

## 3. Fonctionnalités

- **Trois menus** centrés horizontalement sur **chaque** page, dans l'ordre fixe :
  1. `nav.main-menu` — 11 liens vers le site Pascal Delfosse (nouvel onglet) ;
  2. `nav.social-menu` — Pinterest, Flickr, Tumblr, X, YouTube ;
  3. `header.toolbar` — barre d'outils (sticky).
  Le centrage est verrouillé par **trois mécanismes** (CSS `!important`, attribut `style=""`,
  et JS one-shot au chargement) pour qu'aucune feuille de style externe ne puisse le casser.
- **Barre d'outils** :
  - **Musique** — bouton à dégradé animé ; ouvre `musique/index.html` dans une **fenêtre
    séparée** (480×380) nommée `lecteurMusique` réutilisée → l'audio continue pendant la navigation ;
  - **Police** — cycle de 10 polices (système, lisibles hors-ligne) ; le bouton affiche la police
    courante ; persistance via `localStorage["font-idx"]` ;
  - **Accueil** — lien relatif vers la racine ;
  - **Mode clair / sombre** — bascule `data-theme` sur `<html>` ; persistance `localStorage["theme"]`.
- **Lightbox** dans les galeries : clic sur une image → plein écran ; **Échap** ferme ;
  **flèches ←/→** naviguent ; clic sur le fond ferme.
- **Pagination** au-delà de 50 médias : « Précédent · 1 2 3 … · Suivant », page courante non cliquable.
- **Lecteurs audio** HTML5 natifs avec `preload="none"` (économie de bande passante).
- **Variation par page** : forme des tuiles (cercle, hexagone, losange, trapèze, rectangle, carré
  via `clip-path`), dégradés d'en-tête et motifs de fond changent d'une page à l'autre.
- **JavaScript** : un seul écouteur `click` délégué sur `document` (résiste aux réécritures DOM
  d'un script externe), persistance en `try/catch`. Aucun `MutationObserver`, aucun `setInterval`,
  aucun `cssText +=`, aucun `document.write`.

---

## 4. Accessibilité / contraste (vérifié)

Contraste texte/fond vérifié par **calcul du ratio WCAG sur les couleurs réellement rendues**
(thèmes clair **et** sombre). Tous ≥ 4.5:1 (texte normal) ou ≥ 3:1 (large/UI) :

| Élément | Clair | Sombre |
|---|---|---|
| Lien menu principal (blanc/denim) | 8.0 | 5.7 |
| Lien actif (foncé/orange) | 6.1 | 8.0 |
| Lien social | 4.6 | 6.2 |
| Boutons barre d'outils | 12.9 | 13.8 |
| Nom de fichier média | 13.9 | 12.4 |
| Méta (taille/dimensions) | 7.6 | 7.4 |
| Fil d'Ariane | 6.8 | 9.2 |
| Pagination (courante / lien) | 6.1 / 8.0 | 8.0 / 5.8 |

Cas sur dégradé : texte d'en-tête protégé par un voile semi-opaque (≥ 5.99:1 sur toutes les
variantes, y compris l'orange) ; bouton Musique à dégradé animé, texte blanc ≥ 5.05:1 à **toutes**
les phases de l'animation.

---

## 5. Ressources externes (bonus, échec silencieux)

Injectées dans le `<head>` de chaque page, toutes avec `onerror="this.remove()"` quand c'est possible :

- `canonical`, favicons `.png`/`.ico`,
- `Site_Web/style.css`, `Site_Web/basedusite.css`,
- `Site_Web/script.js` (`defer`).

Hors-ligne, ces ressources échouent **sans casser la page** : la totalité de la mise en page, du
contraste et des interactions provient du CSS/JS **inline**.

> **`menu.js` distant volontairement exclu.** Son audit montre `header.innerHTML = menuContent +
> header.innerHTML`, qui recrée tous les nœuds DOM de l'en-tête et détruirait les boutons de la
> barre d'outils. Le menu est donc reproduit en HTML inline. Le `script.js` distant (icônes des
> liens sociaux + réécriture du `<title>`) est conservé : il ne touche que `.social-menu`, et la
> délégation d'événements rend l'interface insensible à ses réécritures.

---

## 6. Menu principal — table de cibles vérifiée (§4 bis)

Source : `index_links.js` (`window.siteLinks[]`) du site distant + test de résolution.
Dernière vérification : **2026-06-04** — **11/11 = HTTP 200**.

| # | Label menu | URL retenue | Statut | Source du mapping |
|---|---|---|---|---|
| 1 | Accueil | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html` | 200 | racine |
| 2 | Menu Rapide | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html` | 200 | fallback racine (aucun équivalent) |
| 3 | Aleatoire | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/sitealeatoire/index.html` | 200 | match |
| 4 | Mes Bannieres | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html` | 200 | match |
| 5 | Musique Pascal | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/La_Musique_Libre/index.html` | 200 | match |
| 6 | Menu Sociaux | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html` | 200 | match |
| 7 | Mon Arts | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Toiles_De_Pascal/index.html` | 200 | match |
| 8 | Video en ligne | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html` | 200 | match |
| 9 | Clips Video | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html` | 200 | match |
| 10 | Folie De Pascal | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html` | 200 | match |
| 11 | Illution Optique | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/300_illusions_Optiques/index.html` | 200 | match |

> Les URL ne sont **jamais** reconstruites par `label.replace(' ','_')` (cause historique de bugs) :
> elles proviennent exclusivement de cette table vérifiée.

---

## 7. Curseurs

Aucun dossier de curseurs (`.cur` / `.ani`) détecté dans cette arborescence — section sans objet.

---

## 8. Récapitulatif chiffré

- **Médias indexés : 1853** (1846 images PNG + 7 morceaux MP3)
- **Pages HTML produites : 40**
- **Collections : 7** (6 séries d'animaux + 1 collection musique)
- **Menu principal : 11/11 entrées raccordées** (HTTP 200, dont 1 fallback documenté : *Menu Rapide*)
