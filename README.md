# 🏓 ft_transcendence

**ft_transcendence** is a high-performance, real-time multiplayer Pong platform and social ecosystem. Developed as the final capstone project of the 42 Network core curriculum, this application integrates complex backend architecture, low-latency data communication, and modern frontend design principles into a seamless Single Page Application (SPA).

---

## 🚀 Project Overview

This isn't just a game; it's a full-fledged social hub. Users can compete in real-time matches, organize global tournaments, communicate via an integrated chat system, and manage their social circles—all within a secure, containerized environment.

### ✨ Key Features

* **🕹️ Real-Time Gameplay:** Low-latency 1v1 Classic and 2v2 Multiplayer Pong powered by WebSockets.
* **🏆 Dynamic Tournaments:** Automated tournament bracket generation and real-time match tracking.
* **💬 Advanced Social Engine:**
    * Instant messaging with private and public channels.
    * Friend management system (Add/Remove/Block).
    * Live user status tracking (Online/Offline/In-Game).
* **🔐 Enterprise-Grade Security:**
    * JWT-based session management.
    * Remote authentication via Google OAuth 2.0.
    * Two-Factor Authentication (2FA) using TOTP (Speakeasy).
* **📊 Personalization & Analytics:**
    * Detailed user profiles with match history and win/loss ratios.
    * Server-side image processing for optimized custom avatars.
* **🌍 Multi-language Support (i18n):** Full localization support for global accessibility.

---

## 🛠️ The Tech Stack

### **Frontend**
* **Engine:** [Vite](https://vitejs.dev/) & Vanilla TypeScript (Type-safe, module-based architecture).
* **Styling:** [Tailwind CSS](https://tailwindcss.com/) for a modern, responsive, and "Neon-Cyber" UI.
* **State Management:** Custom-built global state handler for a smooth SPA experience.

### **Backend**
* **Runtime:** [Node.js](https://nodejs.org/)
* **Framework:** [Fastify](https://www.fastify.io/) — Selected for its extremely low overhead and high throughput.
* **Communication:** [WebSockets](https://socket.io/) for bidirectional, real-time data flow.
* **Security:** Argon2/Bcrypt for hashing and Sharp for secure media processing.

### **Infrastructure**
* **Database:** SQLite (High-efficiency relational storage).
* **Deployment:** [Docker](https://www.docker.com/) & Docker Compose for seamless environment orchestration.

---

## 🏗️ Architecture & Design Patterns

The project follows a **Modular Micro-frontend** approach within a Single Page Application:

1.  **Server-Side Logic:** All game physics and scores are validated on the server to prevent client-side manipulation.
2.  **Observer Pattern:** Used extensively in the frontend to update UI components dynamically as data arrives via WebSockets.
3.  **Security Middleware:** Every request is filtered through a rigorous validation layer checking for JWT integrity and 2FA status.



---

## 🔧 Getting Started

### **Prerequisites**
* Docker & Docker Compose

### **Installation**
1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/34-ata/ft_transcendence.git](https://github.com/34-ata/ft_transcendence.git)
    cd ft_transcendence/src
    ```

2.  **Launch the Environment:**
    ```bash
    docker-compose up --build
    ```

3.  **Access the App:**
    Open `https://localhost:5173` in your browser.
    *(Note: The application uses self-signed SSL certificates for secure HTTPS communication).*

---

## 👥 The Development Team

This project was brought to life by a dedicated team of 5 developers, collaborating closely to solve complex synchronization and architectural challenges

---

## 📜 License

This project is licensed under the **ISC License**.

---
*Developed with ❤️ as part of the 42 Network Curriculum.*