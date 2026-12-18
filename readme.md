# TP – API Explorer : manipuler le DOM avec JavaScript

## 1. Présentation du projet

Bienvenue dans **API Explorer** !

Vous allez compléter une petite page web présentant trois API populaires :

- OpenWeatherMap : une API dédiée à la météo.
- OpenStreetMap : une API liée à la cartographie.
- Google Books API : une API permettant de rechercher des livres.

Votre mission consiste à utiliser JavaScript pour compléter les différentes cartes de présentation et personnaliser l'apparence de la page.

Le HTML et le CSS vous sont fournis. Vous n'avez donc pas besoin de créer la structure de la page ni de réaliser sa mise en forme générale.

**Votre travail se concentre principalement sur JavaScript et la manipulation du DOM.**

## 2. Objectifs pédagogiques

À la fin de ce TP, vous serez capables de :

- Récupérer un élément HTML avec `document.getElementById()`.
- Modifier le contenu d'un élément avec `textContent`.
- Insérer du contenu HTML avec `innerHTML`.
- Modifier la source d'une image avec `.src`.
- Modifier directement le style CSS d'un élément avec `.style`.
- Ajouter une classe CSS avec `classList.add()`.
- Retirer une classe CSS avec `classList.remove()`.

## 3. Organisation du projet

Les trois fichiers nécessaires au projet vous sont fournis :

- `index.html` : la structure de la page.
- `style.css` : la mise en forme de la page.
- `script.js` : le fichier dans lequel vous devez écrire votre code JavaScript.

**Attention :** vous devez principalement travailler dans le fichier `script.js`. Ne modifiez pas la structure HTML fournie.

---

# 4. Les missions à réaliser

## Mission 1 – Activer la navigation et le footer

La navigation et le footer sont déjà présents dans le HTML.

Leur mise en forme CSS est également prête, mais les classes nécessaires ne sont pas encore activées.

Vous devez utiliser JavaScript pour :

1. Récupérer la navigation grâce à son identifiant.
2. Ajouter la classe CSS `navbar-ready`.
3. Récupérer le footer grâce à son identifiant.
4. Ajouter la classe CSS `footer-ready`.

**Notions à utiliser :**
- `document.getElementById()`
- `classList.add()`

**Résultat attendu :** la navigation et le footer doivent retrouver leur apparence prévue dans la maquette CSS.

---

## Mission 2 – Compléter la première carte : OpenWeatherMap

La première carte présente une API spécialisée dans les données météorologiques.

Elle permet notamment de récupérer des informations comme :

- La température.
- Les prévisions météo.
- Le taux d'humidité.
- Les conditions météorologiques.

Vous devez compléter cette carte en JavaScript.

### Travail demandé

1. Récupérer le titre de la carte et afficher : `OpenWeatherMap`.
2. Récupérer la catégorie et afficher : `MÉTÉO`.
3. Récupérer la description et rédiger une présentation de cette API.
4. Récupérer l'image et modifier sa propriété `.src` pour afficher une image en rapport avec la météo.
5. Modifier la couleur du titre avec `.style.color`.
6. Ajouter une information complémentaire dans la zone prévue à cet effet avec `innerHTML`.

**Information complémentaire à afficher :**

Utilisation : Prévisions météo

---

## Mission 3 – Compléter la deuxième carte : OpenStreetMap

La deuxième carte présente une solution de cartographie.

OpenStreetMap est un projet collaboratif permettant de consulter et d'exploiter des données géographiques.

### Travail demandé

1. Récupérer le titre de la carte et afficher : `OpenStreetMap`.
2. Récupérer la catégorie et afficher : `CARTOGRAPHIE`.
3. Récupérer la description et rédiger une présentation de cette API.
4. Récupérer l'image et modifier sa propriété `.src` pour afficher une image en rapport avec la cartographie.
5. Modifier la couleur du titre avec `.style.color`.
6. Ajouter une information complémentaire dans la zone prévue à cet effet avec `innerHTML`.

**Information complémentaire à afficher :**

Utilisation : Cartes interactives

---

## Mission 4 – Compléter la troisième carte : Google Books API

La troisième carte présente une API dédiée aux livres.

Google Books API permet notamment de rechercher des ouvrages et de récupérer différentes informations à leur sujet.

### Travail demandé

1. Récupérer le titre de la carte et afficher : `Google Books API`.
2. Récupérer la catégorie et afficher : `CULTURE`.
3. Récupérer la description et rédiger une présentation de cette API.
4. Récupérer l'image et modifier sa propriété `.src` pour afficher une image en rapport avec les livres ou la lecture.
5. Modifier la couleur du titre avec `.style.color`.
6. Ajouter une information complémentaire dans la zone prévue à cet effet avec `innerHTML`.

**Information complémentaire à afficher :**

Utilisation : Recherche de livres

---

## Mission 5 – Personnaliser les cartes

Maintenant que vos trois cartes sont complétées, vous allez modifier leur apparence directement avec JavaScript.

Vous devez réaliser les modifications suivantes :

- Modifier la couleur de fond de la première carte.
- Modifier la couleur du texte de la description de la deuxième carte.
- Ajouter une bordure à la troisième carte.
- Modifier la taille du titre de la première carte.

**Notions à utiliser :**

La propriété `.style` permet de modifier directement les propriétés CSS d'un élément.

Exemples de propriétés utilisables :

| Propriété CSS | Écriture JavaScript |
|---|---|
| `color` | `element.style.color` |
| `background-color` | `element.style.backgroundColor` |
| `border` | `element.style.border` |
| `font-size` | `element.style.fontSize` |
| `border-radius` | `element.style.borderRadius` |

Attention : en JavaScript, les propriétés CSS composées s'écrivent en camelCase.

Par exemple : `backgroundColor` et non `background-color`.

---

# 5. Bonus – Pour aller plus loin

Vous avez terminé toutes les missions ?

Voici quelques défis supplémentaires pour approfondir vos connaissances.

### Bonus 1 – Personnaliser les catégories

Attribuez une couleur de fond différente à chaque catégorie :

- Météo : bleu.
- Cartographie : vert.
- Culture : violet.

### Bonus 2 – Modifier le footer

Récupérez le footer avec `getElementById()` et modifiez son texte pour afficher un message personnalisé.

### Bonus 3 – Enrichir les cartes

Ajoutez un sous-titre à chaque carte grâce à `innerHTML`.

Vous pouvez utiliser des balises HTML comme `<strong>`, `<em>` ou `<span>`.

### Bonus 4 – Personnaliser la navigation

Modifiez le texte du lien présent dans la navigation avec JavaScript.

### Bonus 5 – Ajouter une classe CSS

Créez une classe CSS `highlight` dans votre fichier CSS, puis ajoutez-la à une carte avec `classList.add()`.

Essayez ensuite de la retirer avec `classList.remove()`.

---

# 6. Aide-mémoire JavaScript

Voici les principales instructions dont vous aurez besoin pendant ce TP.

| Objectif | Syntaxe |
|---|---|
| Récupérer un élément HTML | `document.getElementById("monId")` |
| Modifier un texte | `element.textContent = "Bonjour"` |
| Insérer du HTML | `element.innerHTML = "<strong>Info</strong>"` |
| Modifier une image | `image.src = "url"` |
| Changer la couleur du texte | `element.style.color = "red"` |
| Changer la couleur de fond | `element.style.backgroundColor = "blue"` |
| Ajouter une bordure | `element.style.border = "2px solid red"` |
| Modifier la taille du texte | `element.style.fontSize = "24px"` |
| Ajouter une classe | `element.classList.add("active")` |
| Retirer une classe | `element.classList.remove("active")` |
| Afficher dans la console | `console.log(element)` |
