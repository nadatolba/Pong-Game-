# Network-Based Pong Tournament

An intermediate-level, multi-threaded, network-driven Java application that scales the classic Pong game into an **8-player double-elimination tournament**. The system utilizes a robust client-server architecture to manage real-time gameplay, live lobby broadcasts, and automated tournament bracket progression.

---

## 🚀 Key Features

### 🌐 Advanced Networking & Synchronization
* **Real-Time Java Sockets:** Low-latency UDP/TCP communication delivering paddle-position updates at a strict **60 Hz** refresh rate and instant score event triggers.
* **Multi-Threaded Architecture:** * **Per-Match Game-Loop Threads:** Isolated threads handling individual match physics and state to prevent cross-game lag.
    * **Bracket-Coordinator Thread:** A dedicated manager tracking tournament progression, automatically advancing winners, and broadcasting real-time scores to the lobby.

### 🎨 Premium UI/UX (JavaFX)
* **Smooth Canvas Renderer:** High-performance rendering engine ensuring fluid gameplay movement.
* **Dynamic Visuals:** Immersive ball trail particle effects and an **animated tournament bracket** UI that updates live as matches conclude.

### 📊 Data Persistence & Analytics
* **SQLite Integration:** Structured relational database archiving core tournament metrics:
    * `TournamentRecord`: Historical tournament outcomes and brackets.
    * `MatchReplay`: Full data tracking of ball positions for future replay renderings.
    * `PlayerELO`: A dynamic skill-rating system calculation per user.

### 🎮 Gameplay Variations (Extras)
* **4-Paddle Variant:** Chaotic 2v2 matches requiring team coordination.
* **Obstacle Bricks:** Dynamic obstacles spawned inside the arena to alter ball trajectories and challenge player reflexes.

---

## 🛠️ Tech Stack

* **Language:** Java (JDK 17+)
* **GUI Framework:** JavaFX (Canvas API)
* **Networking:** Java Sockets (TCP/IP)
* **Database:** SQLite (JDBC)
* **Concurrency:** Java Threads & Concurrency Utilities

---

## 📂 Database Schema Overview

* **`PlayerELO`**: Tracks username, current rating, total wins, and total losses.
* **`TournamentRecord`**: Stores tournament ID, date, winner ID, and final bracket state JSON.
* **`MatchReplay`**: Stores frame-by-frame coordinate logs ($x, y$ coordinates and velocity vectors) for match playback.

---

## 🏁 Getting Started

### Prerequisites
* Java Development Kit (JDK) 17 or higher.
* JavaFX SDK configured in your IDE (VS Code / IntelliJ / Eclipse).
* SQLite JDBC Driver.

### Running the Application

1. **Start the Server:**
   Run the main server class to initialize the database and host the tournament lobby.
   ```bash
   java -cp bin:lib/* com.pong.server.TournamentServer
