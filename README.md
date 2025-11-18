# 🎮 Real-Time Multiplayer Chess Web Application

A browser-based **real-time multiplayer chess game** built using **React**, **Node.js**, **Express.js**, and **Socket.io**.  
Two players can join an online room and play chess live with instant move synchronization via WebSockets.

---

## 📝 Abstract
This project implements a real-time multiplayer chess web application that enables two players to compete online with instantaneous updates. Using Socket.io, the system synchronizes moves, validates legal actions, enforces turn-based logic, and handles player disconnections. It demonstrates full-stack development with smooth real-time communication and an interactive UI.

---

## 🚀 Features
- ♟️ Real-time chess gameplay  
- 👥 Online 1v1 multiplayer  
- ✔️ Legal move validation  
- 🔄 Instant board syncing  
- 🔐 Turn-based restrictions  
- 🧩 Game over detection  
- ❌ Disconnect handling  
- 💻 No page refresh required  

---

## 🎯 Objectives
- Enable live multiplayer gameplay  
- Use WebSockets for real-time updates  
- Enforce legal chess rules  
- Provide simple and intuitive UI  
- Handle game interruptions  

---

## 📌 Scope
- Supports online 1v1 matches  
- Works on desktop browsers  
- No AI opponent  
- No database in this version  
- No login or account system  

---

## 🛠️ Technology Stack

### **Frontend**
- React  
- JavaScript  
- HTML / CSS  
- React Hooks  

### **Backend**
- Node.js  
- Express.js  

### **Real-Time Engine**
- Socket.io (WebSockets)

### **Tools**
- VS Code  
- npm  
- Git  
- Deployment: Render  

---

## 📚 Background
Traditional chess apps rely on polling, which introduces delay. WebSockets provide true real-time, bidirectional communication. Integrating React with Socket.io enables instant updates and a responsive UI. Node.js and Express power the lightweight backend.

---

## 🏗️ System Architecture

### Overall Architecture

Player A Browser ↔ React UI ↔ Socket.io ↔ Node.js Server ↔ Socket.io ↔ React UI ↔ Player B Browser


### Flow of Operations
1. Player connects to server  
2. Creates or joins a room  
3. Server pairs two players  
4. Game starts with initial chess layout  
5. Move sent to server  
6. Server validates move  
7. Server broadcasts updated board  
8. Repeats until checkmate / resign / disconnect  

---

## ⚙️ Implementation Details

### **Frontend (React)**
- Chessboard UI using 64 grid cells  
- User interactions trigger move events  
- Real-time updates via socket listeners  
- Components include:
  - `Board` component  
  - Turn indicator ("Your Turn")  

### **Backend (Node.js + Express)**
- Initializes game room/session  
- Manages real-time messaging  
- Stores active rooms and game states in memory  
- Validates chess rules  

### **Socket.io Events**
| Event | Description |
|--------|-------------|
| `connection` | New user connected |
| `joinRoom` | Player joins lobby/game |
| `move` | Player performs a move |
| `updateBoard` | Updated board broadcast |
| `gameOver` | Checkmate or resign |
| `playerDisconnected` | Opponent left |

---

## 💾 Data Storage
- No database used  
- Game state stored temporarily in server memory  
- Future versions may integrate DB for profiles, ratings, and match history  

---

## 🧪 Testing
- Move legality checking  
- Cross-browser + multi-device testing  
- Latency measurement (<100ms)  
- Illegal move prevention  
- Disconnect and reconnection scenarios  
- Simultaneous move prevention  

---

## ✅ Results
- Real-time multiplayer chess fully functional  
- Smooth board updates without refresh  
- Stable gameplay experience  
- Rules enforced correctly  
- Works over LAN and internet  

---

## ⚠️ Challenges Faced
- Maintaining synchronized game state  
- Validating moves without slowing gameplay  
- Handling disconnects and reconnections  
- Managing server-side rooms and events  
- Avoiding race conditions  

---

## 🏁 Conclusion
This project demonstrates the successful development of a real-time multiplayer chess web app using modern web technologies. The integration of React, Socket.io, and Node.js ensures fast communication, accurate move validation, and a fluid user experience.

---

## 🔮 Future Enhancements
- Add AI opponent (Chess engine)  
- Login system and user profiles  
- Match history and DB storage  
- Mobile-responsive UI  
- Spectator mode  
- Player rankings / ELO system  

---

## 📚 References
- React Documentation  
- Node.js & Express Docs  
- Socket.io Documentation  
- Chess.js Library  


