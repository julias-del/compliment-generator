# Compliment & Joke Generator ✨

A warm, modern **Compliment & Joke Generator** built with **HTML, CSS, and vanilla JavaScript**.
This micro-app lets users switch between uplifting compliments and clean, family-friendly jokes, filter compliments by mood, and save favorites for later.

## Features

* **Two content modes**

  * Compliments
  * Clean jokes

* **Mood-based compliment filtering**

  * All
  * Encouraging
  * Confident
  * Kind
  * Creative
  * Calm
  * Fun

* **Favorites drawer**

  * Save compliments or jokes you love
  * Remove saved items anytime
  * Favorites persist using `localStorage`

* **Responsive UI**

  * Desktop layout with sticky favorites sidebar
  * Mobile drawer experience for favorites

* **Micro-interactions**

  * Animated text transitions
  * Toast notifications
  * Reaction buttons for like/dislike
  * Delayed punchline reveal for jokes

* **Modern visual design**

  * Soft gradients
  * Glassmorphism-inspired cards
  * Ambient floating background orbs
  * Rounded UI components and polished shadows

---

## Demo Overview

This app is designed as a lightweight feel-good experience where users can:

1. Choose between **Compliments** and **Jokes**
2. Filter compliment content by mood
3. Generate a new compliment or joke
4. Save favorites to revisit later
5. Enjoy a clean, playful interface with subtle animation

---

## Tech Stack

* **HTML5**
* **CSS3**
* **Vanilla JavaScript**
* **Font Awesome** for icons
* **Google Fonts** (`Lato` and `Nunito`)

No frameworks, libraries, or build tools required.

---

## Project Structure

Because this project is built as a single-file static app, everything lives inside one HTML file:

```bash
project-folder/
└── index.html
```

The file contains:

* **HTML markup**
* **Embedded CSS styles**
* **Embedded JavaScript logic**
* **Compliment and joke data arrays**

---

## How It Works

### Compliments

Compliments are stored as objects with:

* `text`
* `mood`

When the user selects a mood filter, the app narrows the compliment pool and randomly displays one from the matching category.

### Jokes

Jokes are stored as objects with:

* `setup`
* `punchline`

When a joke is generated:

* The setup appears first
* The punchline is revealed after a short delay for comedic timing

### Favorites

Favorites are stored in browser `localStorage` under:

```js
cg-favorites-v2
```

Each saved favorite stores:

* `type` (`compliment` or `joke`)
* `text`
* `mood`

---

## Installation / Usage

### Option 1: Open locally

1. Download or copy the project file
2. Save it as `index.html`
3. Open it in any modern browser

### Option 2: Run with VS Code Live Server

If you use Visual Studio Code:

1. Open the project folder
2. Install the **Live Server** extension
3. Right-click `index.html`
4. Select **Open with Live Server**

---

## Customization

### Add more compliments

Inside the `compliments` array, add new objects like:

```js
{
  text: "You make difficult things feel a little lighter.",
  mood: "encouraging"
}
```

### Add more jokes

Inside the `jokes` array, add new objects like:

```js
{
  setup: "Why did the calendar get promoted?",
  punchline: "Because it had a lot of dates."
}
```

### Add new mood categories

To add a new mood:

1. Add a new mood button in the filter UI
2. Add compliments using that mood value
3. Ensure the display label logic supports it if needed

Example mood:

```js
mood: "hopeful"
```

---

## Accessibility & UX Notes

This project includes several usability enhancements:

* Semantic HTML structure
* ARIA labels for controls
* Keyboard support for closing the favorites drawer with `Esc`
* Large touch-friendly buttons
* Responsive layout for smaller screens
* Clear visual state changes for active tabs, moods, and saved items

---

## Possible Future Enhancements

Here are a few ideas for expanding the app:

* **Dark mode toggle**
* **Search favorites**
* **Copy-to-clipboard button**
* **Share favorite to social media**
* **Custom user-submitted compliments/jokes**
* **Category filters for jokes**
* **Sound effects or haptic-style feedback**
* **Animation settings / reduced motion support**
* **Daily compliment mode**
* **Theme switching (playful, cozy, minimal, etc.)**

---

## Screens / Main UI Sections

* Hero section
* Mode tabs (Compliments / Jokes)
* Mood filter chips
* Main content card
* Reaction buttons
* Favorites drawer
* Toast notifications
* Mini stats panel

---

## Browser Support

This project should work in all modern browsers, including:

* Chrome
* Edge
* Firefox
* Safari

Because it uses modern CSS features like:

* `backdrop-filter`
* CSS variables
* flexbox/grid
* `clamp()`

older browsers may not render the full visual experience exactly the same.

---

## Credits

* **Fonts:** Google Fonts (`Lato`, `Nunito`)
* **Icons:** Font Awesome
* **Design + front-end implementation:** Built as a polished static micro-app using HTML, CSS, and vanilla JavaScript

---

## License

This project is open for personal, educational, and portfolio use.
If you plan to use it commercially, consider adding a formal license such as **MIT**.

---

## Author Notes

This project was created as a fun, polished front-end micro-app focused on:

* positive user experience
* emotional design
* simple interactivity
* clean visual presentation without a framework

It’s a great portfolio piece for demonstrating:

* vanilla JavaScript state handling
* responsive UI design
* localStorage usage
* polished micro-interactions
* single-file application architecture
