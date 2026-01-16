# AI Random Quote Generator

A sleek, Netflix-style **Random Quote Generator** built using **HTML, CSS, and JavaScript**.  
This project displays inspirational, philosophical, and cultural quotes from great personalities with a modern **glassmorphism UI** and smooth interactions.

---

## ✨ Features

- 🎯 Random quote generation on button click  
- 🧠 Quotes from **great personalities** across philosophy, science, leadership, music, and culture  
- 🎨 Modern **glassmorphism UI** with gradient background  
- ⚡ Lightweight & fast — no external libraries  
- 💻 Fully client-side (HTML + CSS + JS)

---

## 🛠️ Tech Stack

- **HTML5** – Structure  
- **CSS3** – Styling (Glassmorphism + Gradient UI)  
- **JavaScript (Vanilla)** – Logic & Randomization  

---

## 📂 Project Structure

AI-Random-Quote-Generator/
│
├── index.html # Main HTML file (contains CSS & JS)
└── README.md # Project documentation

yaml
Copy code

---

## 🚀 How It Works

1. A predefined array of quotes is stored in JavaScript.
2. Clicking the **Generate Quote** button:
   - Shows a short loading state
   - Randomly selects a quote-author pair
   - Displays it dynamically on the screen
3. Every click generates a new quote.

---

## ▶️ How to Run

### Option 1: Local
1. Download or clone the repository
2. Open `index.html` in any modern browser

### Option 2: CodePen / Online Editor
- Paste the entire HTML file into a CodePen or similar platform
- Click **Run**

---

## 📜 Example Quote Output

> “Imagination is more important than knowledge.”  
> — Albert Einstein

---

## 🎨 UI Highlights

- Gradient background for a premium feel  
- Blurred glass container using `backdrop-filter`  
- Smooth hover effects on buttons  
- Responsive design for mobile and desktop  

---

## 🔧 Customization

- Add more quotes inside the `quotes` array:
```js
{ text: "Your quote here", author: "Author Name" }
Change theme colors in CSS:

css
Copy code
background: linear-gradient(135deg, #1d2671, #c33764);
Adjust animation delay:

js
Copy code
setTimeout(() => { ... }, 600);
🔮 Future Enhancements
Fetch quotes from an API

Category-based filtering (Philosophy, Music, Science, etc.)

Dark/Light mode toggle

Share quote to social media

Convert to React / Next.js

📜 License
This project is open for educational and personal use.

👤 Author
KS Ankith
Aspiring AI & ML Engineer

