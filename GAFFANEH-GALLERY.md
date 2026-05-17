# Gaffaneh Gallery — Documentation Projet

> Galerie d'art contemporain — Toiles, Tableaux & Fresques d'Exception

---

## Présentation

**Gaffaneh Gallery** est une landing page d'art contemporain pensée pour présenter des œuvres originales : toiles, tableaux encadrés et fresques murales sur commande. Le site vise un positionnement haut de gamme et une visibilité maximale sur les moteurs de recherche.

---

## Architecture des fichiers

```
Gaffaneh-Gallery/
├── index.html          # Landing page principale (HTML sémantique)
├── styles.css          # Design system complet (CSS vanilla)
└── GAFFANEH-GALLERY.md # Ce fichier — documentation projet
```

---

## Design System

### Style
- **Exaggerated Minimalism** × **Dark Mode OLED**
- Fonds noirs profonds (`#080808`), contrastes forts, typographie monumentale
- Accent doré (`#C9A84C`) — signature luxe & art

### Typographie
| Rôle | Police | Poids |
|------|--------|-------|
| Titres / Display | Bodoni Moda | 700–900 |
| Texte courant | Jost | 200–500 |
| Labels / Tags | Jost | 400–600 |

### Palette de couleurs
| Token | Valeur | Usage |
|-------|--------|-------|
| `--bg` | `#080808` | Fond principal |
| `--surface` | `#111111` | Sections alternées |
| `--gold` | `#C9A84C` | Accent principal, CTAs |
| `--gold-light` | `#E8C97A` | Italiques, survols |
| `--cream` | `#F5F0EB` | Titres, texte principal |
| `--text-muted` | `#888880` | Corps de texte |
| `--border` | `#2a2a2a` | Bordures discrètes |

---

## Sections de la landing page

| # | Section | Description |
|---|---------|-------------|
| 1 | **Navigation** | Flottante, fond transparent → glassmorphism au scroll |
| 2 | **Hero** | Plein écran, typographie monumentale, stats animées |
| 3 | **Manifeste** | Citation artistique + visuels picturaux |
| 4 | **Collections** | 3 cartes — Toiles / Tableaux / Fresques |
| 5 | **Galerie** | Grille masonry 3 colonnes, filtres par catégorie |
| 6 | **Fresques** | Bandeau défilant, présentation commandes murales |
| 7 | **L'Artiste** | Portrait, biographie, distinctions |
| 8 | **Collectionneurs** | 3 témoignages clients |
| 9 | **Contact** | Formulaire + coordonnées |
| 10 | **Footer** | Navigation, réseaux sociaux, mentions légales |

---

## SEO

### Balises optimisées
- `<title>` — Gaffaneh Gallery — Art Contemporain | Toiles, Tableaux & Fresques d'Exception
- `<meta name="description">` — 160 caractères, mots-clés primaires inclus
- `<meta name="keywords">` — galerie d'art, toiles, tableaux, fresques, art contemporain…
- `<link rel="canonical">` — URL canonique définie
- `<meta robots>` — index, follow

### Open Graph & Twitter Card
- Toutes les balises `og:` configurées pour le partage social
- `twitter:card` en format `summary_large_image`

### Données structurées (Schema.org)
- Type : `ArtGallery`
- Inclut : nom, description, URL, image, offre

### HTML sémantique
- `<header>`, `<main>`, `<footer>`, `<section>`, `<article>`, `<nav>`, `<address>`
- Niveaux de titres cohérents (`h1` unique → `h2` par section → `h3` par œuvre)
- Attributs `aria-label`, `aria-labelledby`, `role`, `aria-hidden`

### Performance
- Zéro dépendance JS externe — vanilla uniquement
- Google Fonts avec `rel="preconnect"` et `display=swap`
- Images : `<img>` avec `alt` (prévu pour WebP + `srcset` en production)
- Animations respectant `prefers-reduced-motion`
- `IntersectionObserver` pour les animations au scroll (lazy)

---

## Accessibilité (WCAG AA)

- Contraste texte : minimum 4.5:1 sur fond sombre
- Focus visible sur tous les éléments interactifs (outline doré)
- Navigation clavier complète (tab order logique)
- Bouton burger avec `aria-expanded` et `aria-controls`
- Formulaire : tous les `<input>` liés à leur `<label>` via `for`/`id`
- Images décoratives avec `aria-hidden="true"`

---

## Responsive

| Breakpoint | Comportement |
|-----------|-------------|
| ≥ 1024px | Layout complet — grilles 3 colonnes, split views |
| 768–1023px | Grilles passent en 1 colonne, nav burger |
| 480–767px | Masonry 2 colonnes, formulaire pleine largeur |
| < 480px | Masonry 1 colonne, hero actions en colonne |

---

## Mises à jour futures recommandées

- [ ] Remplacer les placeholders CSS par de vraies photos haute résolution (WebP)
- [ ] Ajouter un favicon SVG + `apple-touch-icon`
- [ ] Intégrer un formulaire de contact backend (Formspree / Netlify Forms)
- [ ] Ajouter Google Analytics 4 (via `gtag.js`)
- [ ] Créer une page `/galerie` complète avec pagination
- [ ] Créer des pages `/collection/toiles`, `/collection/tableaux`, `/collection/fresques`
- [ ] Implémenter le sitemap XML et robots.txt
- [ ] Ajouter les réseaux sociaux réels dans le footer

---

## Stack technique

| Composant | Choix |
|-----------|-------|
| HTML | HTML5 sémantique — aucun framework |
| CSS | Vanilla CSS — Custom Properties (tokens) |
| JavaScript | Vanilla ES6+ — aucune dépendance |
| Fonts | Google Fonts (Bodoni Moda + Jost) |
| Icons | SVG inline (Heroicons / Lucide) |

---

*Projet créé le 01 mai 2025 — Gaffaneh Gallery*
