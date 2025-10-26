# ⚡ QuickBite – Mixed Cuisine Food Ordering App

QuickBite is a **responsive web-based food ordering application** built using **HTML**, **Tailwind CSS**, and **JavaScript**.  
It allows users to browse a variety of dishes, adjust quantities, add items to their cart, view totals, and simulate a checkout.  
The app also features an interactive chat assistant and a detailed “About Us” section with embedded video.

---

## 🍔 Features

- ✅ **Interactive Menu** – Displays multiple food categories (Sushi, Burgers, Pasta, Fries, etc.) with pricing and descriptions.  
- ✅ **Add to Cart** – Users can add food items to a live cart with quantity controls.  
- ✅ **Dynamic Total Calculation** – Cart updates instantly as items are added.  
- ✅ **Checkout Simulation** – Generates a checkout message confirming total order cost.  
- ✅ **Responsive Design** – Fully optimized for desktop, tablet, and mobile screens using Tailwind CSS.  
- ✅ **About Us Section** – Features company story, mission, and services with an embedded video.  
- ✅ **Chat Popup Widget** – A friendly floating chatbot appears after a few seconds to assist users.

---

## 🧱 Built With

- **HTML5** – Structure and layout  
- **Tailwind CSS (CDN)** – Responsive and modern styling  
- **JavaScript (Vanilla)** – Interactivity, dynamic cart, and chatbot logic  

---

## 🧩 Project Structure

(currently there are more images and logos for other restauremnts that will be added later)
QuickBite/
│
├── index.html              # Main project file
├── images/                 # Folder for all images used in menu and logo
│   ├── sushi.jpg
│   ├── pasta.jpg
│   ├── burger.jpg
│   ├── garlicbread.jpg
│   ├── pizza.jpg
│   └── …more
│
├── videos/
│   └── quickbite.mp4       # Video for About Us section
│
└── README.md               # Project documentation
---

## 🚀 How to Run the Project

1. Download or clone this repository.  
2. Make sure all image and video files are in the correct folders (`images/`, `videos/`).  
3. Open `index.html` directly in your web browser.  
4. Explore the menu, add items to the cart, and test checkout and chat features.

---

## 💡 Key JavaScript Functions

| Function | Description |
|-----------|-------------|
| `changeQty(id, amount)` | Increases or decreases quantity of selected item. |
| `addToCart(name, price, qtyId)` | Adds the selected item and quantity to the cart array. |
| `updateCart()` | Updates cart display and calculates total cost dynamically. |
| `checkout()` | Simulates final checkout and resets cart. |
| Chat Script | Controls the “How can I help you today?” popup and responses. |

---

## 🎨 About the App

QuickBite bridges the gap between **convenience and cravings**.  
Our goal is to make ordering food online as smooth, fast, and enjoyable as possible.  

This project demonstrates how **front-end web technologies** can be combined  
to build a complete and interactive food-ordering experience — all in a single-page web app.

---

## 👨‍💻 Author

**Nabih Sabeh**  
📧 *Developed as part of a Full Stack Web Development coursework project.*

---

## 📝 License

This project is for **educational purposes only**.  
All restaurant names, images, and videos are used as examples for learning  
and are not intended for commercial use.

---