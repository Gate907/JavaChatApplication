Java Chat Application 🚀

A real-time encrypted chat and file-sharing application built using Java Swing, Socket.IO, and MySQL (XAMPP).
The system provides end-to-end privacy, secure file sharing, emojis, and an interactive user interface.

✨ Features

🔐 Secure Login & Registration (MySQL backend, password protection)

💬 One-to-One & Group Chat (real-time messaging)

📁 Encrypted File Sharing with blur-hash previews

😀 Emoji Support for interactive messaging

👤 User Profiles (profile picture, gender, status)

📡 Online/Offline Status updates in real-time

🔄 Auto-Reconnect on network failure

⚡ Lightweight Deployment (single JAR + XAMPP MySQL)

🛠️ Tech Stack

Frontend: Java Swing (UI)

Backend: Java (Netty-SocketIO)

Database: MySQL (XAMPP Server)

Encryption: AES-256-GCM (client-side encryption/decryption)

Transport: JSON + WebSocket (socket.io)

Configure Database Connection
Update your database configuration in the project:

db.url=jdbc:mysql://localhost:3306/chat_app
db.user=root
db.password=

📸 Screenshots

Login & Registration

Chat Dashboard

Messaging + Emojis

File Sharing with Previews


This project is licensed under the MIT License – feel free to use, modify, and distribute.

👉 Would you like me to generate this as a README.md file so you can directly drop it into your GitHub repo?
