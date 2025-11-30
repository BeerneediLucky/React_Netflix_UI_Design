# 🎬 Netflix Landing Page (React + CDN Version)

A simple Netflix-style landing page created using **React (via CDN)**, **Bootstrap 5**, and **pure HTML/CSS** — without any local Node.js or npm installation.  
This project is perfect for beginners who want to understand how React works directly inside a browser using Babel.

---

## 🚀 Features

- ✔ Built using **React 18 (CDN)**  
- ✔ Runs inside a **single HTML file**  
- ✔ Netflix-like UI with dark background  
- ✔ Bootstrap 5 modal-based Sign-In form  
- ✔ Responsive layout  
- ✔ JSX compiled in-browser using **Babel Standalone**  
- ✔ No Node.js / Vite / Create-React-App required  

---

## 🛠 Technologies Used

| Technology | Purpose |
|-----------|----------|
| **React 18 (CDN)** | UI Components |
| **ReactDOM 18 (CDN)** | Rendering |
| **Babel Standalone** | JSX → JavaScript in browser |
| **Bootstrap 5** | Layout, forms, modal |
| **HTML / CSS** | Structure & styling |

---

## 📂 Project Structure

project-folder/
│
├── index.html # Main React + Bootstrap page
└── images/
└── netflix_background.jpg


---

## 📌 How to Run This Project

1. Download or clone the repository  
2. Make sure image path is correct:


images/netflix_background.jpg

3. Open **index.html** directly in any browser (Chrome recommended)

That's it — no installation needed.

---

## 🔧 How It Works (Short Explanation)

This project uses CDN links to load React:

```html
<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>


JSX is written inside:

<script type="text/babel">
  // React components here...
</script>


React then renders the main component:

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<NetflixIndex />);

📸 Screenshot (Optional)

Add your project screenshot here

![Netflix Landing Page](./screenshot.png)

⚡ Future Enhancements

Add movie carousel

Create multiple sections like Trending, Top Picks

Add Firebase authentication

Add complete login/signup pages

🤝 Contributing

Pull requests are welcome.
For major changes, please open an issue first to discuss what you would like to modify.

📄 License

This project is for educational purposes only.
Not affiliated with Netflix.

👨‍💻 Author

Beerneedi Lucky
React & Frontend Developer
GitHub: https://github.com/BeerneediLucky


---

If you want, I can also create:

✅ A **README with images**  
✅ A **more professional portfolio-style README**  
✅ A **very long advanced README** with badges, shields, and deployment links  

Just type: **"upgrade README"** or **"give badges"**.
