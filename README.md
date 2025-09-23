# Friendly Dev Frontend 💻

This is the **frontend repository** for **Friendly Dev**, a dynamic blog platform built with React.  
It demonstrates advanced frontend development practices such as **data fetching with React Router (framework mode)**, **state management**, and seamless integration with a **Headless CMS** and third-party services.

👉 The backend for this project is available in a **[this repository](https://github.com/Ninadshirsat/friendly-dev-backend)**.

---

## ✨ _Key Features_

- **Advanced Routing & Data Fetching**
  - Uses React Router (framework mode) for complex routing and efficient data loading.
  - Implements `loader` and `clientLoader` functions, plus `HydrateFallback` for smooth hydration.

- **Headless CMS Integration**
  - Connects to **Strapi** to dynamically fetch and display blog posts, categories, and other content.

- **Media Management**
  - Integrated with **Cloudinary** for image storage, optimization, and delivery.

- **Animations**
  - Uses **Framer Motion** for rich, fluid animations and transitions.

- **Content Display**
  - Renders markdown from Strapi using a markdown library.
  - Styles long-form content beautifully with **Tailwind Typography**.

- **Data Handling**
  - **JSON Server**: Mock backend for prototyping and development.
  - **Pagination**: Efficiently handles large lists of blog posts.
  - **Contact Form**: Integrated with **Formspree** for secure submissions.

---

## 🛠️ _Technologies Used_

- **Frontend Framework:** React
- **Build Tool:** Vite
- **Routing:** React Router (Framework Mode)
- **Styling:** Tailwind CSS, Tailwind Typography Plugin
- **Animation:** Framer Motion
- **CMS:** Strapi (Headless CMS)
- **Media:** Cloudinary
- **Forms:** Formspree
- **Mock Backend:** JSON Server

---

## _⚙️ Installation_

1. **Clone the repository**:

```bash
git clone https://github.com/Ninadshirsat/friendly-dev-frontend.git
```

2. **Navigate to the project directory**:

```bash
cd friendly-dev-frontend
```

3. **Install dependencies**:

```bash
npm install
```

## Live Demo Setup

This project consists of **two repositories deployed on different hosting websites**:

- **Backend (Strapi CMS):** [Friendly Dev Backend](https://friendly-dev-backend-01d6.onrender.com)
- **Frontend (React App):** [Friendly Dev Frontend](https://friendly-dev-frontend-taupe.vercel.app)

### 🛠 How to Run

1. **Start the Backend First**  
   The backend (Strapi CMS) must be running before the frontend can fetch data.
   - Local: `npm run develop` (backend repo)
   - Or use the deployed backend: [https://friendly-dev-backend-01d6.onrender.com](https://friendly-dev-backend-01d6.onrender.com)

2. **Then Start the Frontend**  
   Once the backend is running:
   - Local: `npm run dev` (frontend repo)
   - Or use the deployed frontend: [https://friendly-dev-frontend-taupe.vercel.app](https://friendly-dev-frontend-taupe.vercel.app)

> ⚠️ **Important:** Always ensure the backend is running before starting the frontend, otherwise the app will not load blog data.

## _🔧 Configuration_

Before running the app, create a .env file in the root of the project and add:

env
VITE_STRAPI_URL=<Your Strapi API URL>
VITE_API_URL=<Your localhost ID>

## 🚀 _Usage_

Start JSON Server (for mock backend during development):

```bash
npx json-server --watch db.json --port 8000
```

Ensure you have json-server installed globally or as a dev dependency.

Start the development server:

```bash
npm run dev
```

Open your browser and visit: http://localhost:5173

🤝 Contributing
Contributions are always welcome!

1. **Fork the project**

2. **Create your feature branch**

```bash
git checkout -b feature/AmazingFeature
```

3. **Commit your changes**

```bash
git commit -m 'Add some AmazingFeature'
```

4. **Push to the branch**

```bash
git push origin feature/AmazingFeature
```

5. **Open a Pull Request**

_License_
Distributed under the MIT License. See LICENSE for more information.
