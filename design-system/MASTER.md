# Le Brasier de Mvog-Ada — Design System (source of truth)

> **Statut :** système curaté, propriétaire du rendu. Le résultat brut de `--design-system`
> (« Webinar Registration », indigo `#1E1B4B`, vert `#22C55E`, Righteous + Poppins) est écarté :
> il vise une inscription à un webinaire et contredit le brief (ambiance soirée, braise,
> bois brûlé, une seule accentuation, pas de néon). Les recherches `ux`, `typography`, `style`,
> `color` et `landing` ont nourri les décisions ci-dessous ; les règles du brief priment.

## 1. Positionnement visuel

- **Nom du style :** Braise éditoriale (*editorial hearth*).
- **Idée :** un restaurant de quartier à Yaoundé traité comme une maison d'édition culinaire :
  grands titres Fraunces, filets fins couleur argile, beaucoup de vide, et **un seul moment
  spectaculaire** — le sceau de braise animé du hero (feu de bois, bûches, étincelles).
- **Pattern de page :** *Hero + offre + CTA* adapté au local : barre flottante avec CTA WhatsApp,
  hero à gauche (nom + promesse + deux CTA), carte en trois familles, soirées, nous trouver.
  CTA principal : WhatsApp. CTA secondaire : téléphone. CTA répété dans le hero, la carte,
  les soirées, l'en-tête et le pied de page.
- **Mood :** soirée, bois brûlé, braise, chaleur sobre, proximité. Pas de folklore décoratif,
  pas de photos inventées, pas de néon.

## 2. Palette (6 couleurs)

| Rôle | Hex | Variable | Usage |
|---|---|---|---|
| Fond carbonisé | `#16110E` | `--char` | Fond principal, texte sur bouton braise |
| Fumée / panneau | `#211813` | `--hearth` | En-tête scrollé, panneaux, section soirées |
| Argile | `#8A6753` | `--clay` | Filets, bordures, points de repère (non textuel) |
| Os | `#F5EDE0` | `--bone` | Texte principal, titres, focus |
| Braise pâle | `#CDBFB0` | `--smoke` | Texte secondaire |
| Braise | `#FF6B2A` | `--ember` | **Unique accent** : CTA, icônes, art du hero, liens au survol |

- Contrastes vérifiés : os/fond 16,1:1 ; braise pâle/fond 10,4:1 ; braise/fond 6,6:1 ;
  fond/braise 6,6:1 ; os/panneau 15:1. L'argile (3,4:1) est réservée aux bordures décoratives.
- Survol du bouton braise : passage au fond os + texte carbonisé (pas de nouvelle couleur).
- **Interdits :** crème + terracotta, noir profond + néon, dégradés sur le texte.

## 3. Typographie

| Rôle | Police | Fichier auto-hébergé | Graisses |
|---|---|---|---|
| Display | **Fraunces** (serif variable, opsz) | `fonts/fraunces-600.woff2` | 600 romain, 500 italique |
| Texte | **Instrument Sans** | `fonts/instrument-sans-var.woff2` | 400–700 |

- Pourquoi : Fraunces apporte la chaleur et le caractère « imprimé » sans tomber dans le
  Playfair générique ; Instrument Sans garde les textes et boutons nets, contemporains et
  très lisibles. Le contraste serif / sans est franc, la hiérarchie reste calme.
- **Échelle fluide :**
  - `--step--1` : 13 → 14 px (mentions, prix, notes)
  - `--step-0` : 16 → 17 px (corps)
  - `--step-1` : 18 → 20 px (chapeau)
  - `--step-2` : 24 → 30 px (h3)
  - `--step-3` : 34 → 52 px (h2)
  - `--step-4` : 42 → 68 px (titres de section)
  - Hero : nom `clamp(3.55rem, 4.4vw + 3.1rem, 7.15rem)` ; lieu en italique ; précision en sans.
- Longueur de ligne : 62ch maximum pour les paragraphes, 46ch pour le texte du hero.
- Fallbacks avec `size-adjust` : `Fraunces Fallback` (Georgia) et `Instrument Fallback` (Arial).
- `font-display: swap`, préchargement du seul Fraunces 600 (police du LCP).
- **Interdits :** eyebrows en majuscules, titres en sans, cinquième taille de titre, texte en dégradé.

## 4. Espacement, grille, formes

- Grille : largeur max **1080 px**, gouttière `clamp(1.25rem, 4vw, 2.5rem)`.
- Rythme : 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128 px.
- Sections : `padding-block: clamp(4.5rem, 8vw, 7rem)` ; en-tête de section en grille 2 colonnes
  (titre à gauche, chapeau à droite) sur desktop.
- Points de rupture : **640 / 768 / 1024 px** (la navigation passe en barre complète à 900 px).
- Formes : angles 4 px pour les boutons, 14 px pour la barre flottante, 12 px pour le panneau
  mobile. Pas de cartes arrondies uniformes, pas d'ombres génériques : les séparations se font
  par filets d'argile et aplats de couleur.
- Barre flottante : détachée du bord (`top: 12px`, marges latérales égales à la gouttière).

## 5. Effets et mouvement

- **Moment mémorable :** sceau « feu de bois » dessiné en SVG inline (soleil de braise, flamme
  découpée, bûches, tisons) + étincelles qui montent en boucle lente (8–14 s). Uniquement
  `transform` et `opacity`.
- Entrée du hero : fondu + montée (`translateY(16px)` → 0), 720 ms, `ease-out` personnalisé,
  décalage de 60–80 ms entre les blocs. Le titre reste peint immédiatement (LCP).
- Sections : révélation unique via `IntersectionObserver` sur les blocs de section, pas sur
  chaque carte. `prefers-reduced-motion: reduce` supprime tout.
- Survols : couleur, bordure ou opacité uniquement, 180–220 ms. Aucun `scale`, aucun changement
  de largeur/hauteur/position.
- En-tête : passage à un fond plus opaque au scroll via `IntersectionObserver` sur une sentinelle.
- Aucune vidéo, aucun son automatique, aucun filtre coûteux, aucun `backdrop-filter`.

## 6. Composants clés

- **En-tête flottant :** marque (flamme + « Le Brasier »), liens Carte / Soirées live /
  Nous trouver, bouton WhatsApp braise, bouton menu mobile 44 × 44 px.
- **Boutons :** primaire braise (texte carbonisé) ; secondaire fantôme (bordure os) ; min 52 px
  de haut ; icône à gauche uniquement, jamais de flèche « → ».
- **Carte :** trois colonnes séparées par des filets verticaux ; chaque ligne = nom + mention
  « nom à confirmer », prix « à confirmer » ; note de commande dans un panneau à filet braise.
- **Soirées :** deux blocs éditoriaux ouverts (pas de cartes), icônes Lucide, mentions
  « à confirmer », un bouton WhatsApp pour demander le programme.
- **Nous trouver :** adresse en display, liens de contact en liste (Google Maps, téléphone,
  WhatsApp), horaires dans un panneau à filet braise supérieur.
- **Pied de page :** marque, tagline, rappel des ancres, copyright, « Site réalisé par Next Lens ».

## 7. Anti-patterns (à ne jamais introduire)

- Crème + terracotta, noir + néon, indigo + vert du template « webinar ».
- Eyebrow tout en majuscules, numérotation 01/02/03 décorative, badges « Live » clignotants.
- Cartes identiques arrondies avec ombre portée générique, blobs décoratifs, dégradés sur le texte.
- « → » ajouté aux boutons, emojis utilisés comme icônes, icônes de jeux différents.
- Prix, plats, avis, notes, photos ou adresse inventés ; toute inconnue porte « à confirmer ».
- Animation de `width`, `height`, `top`, `left`, `box-shadow` ; `scale` au survol ; autoplay.
- Script tiers, chat embeds, polices Google distantes, CSS externe bloquant, `@import`.
- Texte caché, bourrage de mots-clés, double URL canonique, données structurées sans correspondance
  visible.

## 8. Garde-fous techniques

- CSS critique inline, JavaScript en module inline (< 10 Ko), aucune ressource tierce au chargement.
- Poids cible < 150 Ko hors polices ; LCP < 2,0 s ; TBT < 50 ms ; CLS < 0,05 sur mobile.
- Un seul `h1`, hiérarchie h1 → h2 → h3, contrastes AA, focus visible, cibles ≥ 44 px.
- HTML sémantique, ancres fonctionnelles sans JavaScript, menu mobile avec `aria-expanded`,
  fermeture par Échap et clic extérieur.
