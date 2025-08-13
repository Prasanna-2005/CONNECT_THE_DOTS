## 🎯 Connect the Dots Game (Python Curses + Socket Programming)

### 📝 Overview
**Connect the Dots** is a text-based multiplayer game built using **Python’s Curses** library for TUI (Text-based User Interface) and **Socket Programming** for real-time player interaction.  
Two players connect over the network, are randomly assigned either **Red** or **Green**, and take turns drawing lines on a shared grid.  
Whenever a player completes the edges of a box, that box is filled with their color.  

The game continues until all boxes are filled — the player with the **maximum colored cells** wins.  

---

### 🛠️ Tech & Concepts Used
- **Curses** – For building colorful, interactive text-based UIs.  
- **Socket Programming** – To connect two players in real time over the network.  
- **OOP (Object-Oriented Programming)** – For clean, modular game logic.  
- **Threading** – To handle simultaneous input and game updates smoothly.  

---

### 🎮 Gameplay Flow
1. Two players join the game over the network.  
2. Each player is assigned a **Red** or **Green** color randomly.  
3. Players take turns drawing edges in the grid.  
4. Completing a square earns the player that cell, filled with their color.  
5. The game ends when all cells are filled — **highest score wins**.  

---

### 💡 Learning Experience
This was my **first project with Curses**.  
It gave me:
- A solid understanding of building **minimalistic graphic games** in a terminal.  
- Practical experience in **threading** and **OOP**.  
- A deeper grasp of **real-time multiplayer game logic** using sockets.  
