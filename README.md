# 📌 Riddle Flip-Card Game  
### **Created by: Adeyeye**

---

## 📖 Project Overview
This project is a **Riddle Flip-Card Game** built using **HTML**, **CSS**, and **JavaScript (jQuery)**.  
Each card displays a **riddle hint** on the front, and when clicked, it **flips** to reveal the answer.

The game contains **20 cards**, arranged in a **5-column, 4-row responsive grid**.

---

## 🧱 Technologies Used
- **HTML5** – Structure of the cards and layout  
- **CSS3** – Styling, animations, responsiveness, card design  
- **JavaScript (jQuery 3.7.1)** – Card flipping logic  
- **CSS Grid** – Layout of the 20 cards  

---

## 🎨 Design Features
- Glass-morphism card effect  
- Gradient backgrounds  
- Smooth 3D flip animation  
- Glow and shadow effects  
- Rounded card corners  
- Fully responsive layout  
- Clean and modern UI design  

---

## ⚙️ How It Works

### **1. HTML Structure**
Each card has two sides:
- `.card-front` → shows the riddle hint  
- `.card-back` → shows the riddle answer  

Both are inside a single `.card` element.

### **2. CSS Flip Animation**
The flip animation is created using:

```css
transform: rotateY(180deg);
transition: transform 0.6s ease;# riddle-game
