# x86 Assembly Weighted Voting System

A command-line simulation of a weighted voting system for a competition's finale round, implemented in 8086 Assembly Language. This project demonstrates fundamental Assembly concepts including data structures, DOS interrupts (INT 21H), user authentication, and weighted voting logic.

---

## 📋 Features

### User Roles & Authentication
- **Spectator (Audience)**: Login IDs `101–130`
- **Contestant**: Login IDs `201–220`
- **Judge**: Login IDs `301–305`
- **Admin**: Password-protected (Password: `10`)

### Weighted Voting Logic
| Role | Vote Weight |
|------|-------------|
| Spectator | 1 point |
| Contestant | 2 points |
| Judge | 3 points |

### Admin Panel
- View comprehensive vote summary
- Declare winner based on highest weighted vote count
- Secure password authentication

---

## 🏗️ Program Architecture

### Memory Model
```
.MODEL SMALL
```

### Sections
- **`.DATA`** → Variables, login arrays, vote counters, message strings
- **`.CODE`** → Execution logic, menu handlers, I/O operations

---

## 🔧 Key Procedures

| Procedure | Description |
|-----------|-------------|
| `MainMenu` | Displays main menu and role selection options |
| `SpectatorSection` | Handles spectator ID input and validation |
| `ContestantSection` | Handles contestant ID input and validation |
| `JudgesSection` | Handles judge ID input and validation |
| `VoteSpectator` | Records spectator votes (weight: 1) |
| `VoteContestant` | Records contestant votes (weight: 2) |
| `VoteJudge` | Records judge votes (weight: 3) |
| `AdminSection` | Authenticates admin access |
| `AdminMenu` | Provides admin panel options |
| `ShowSummary` | Displays complete voting statistics |
| `FindWinner` | Calculates and declares the winner |
| `DisplayNumber` | Converts numeric values (AX) to ASCII output |

---

## 🚀 How to Compile and Run

### Prerequisites
- **Emu8086 IDE** installed on your system

### Steps

1. **Open Project**
   ```
   Emu8086 → File → New → COM file
   ```

2. **Paste Source Code**
   - Copy contents from: `341_06_06_22101469_22201946_22301719.txt`
   - Paste into the Emu8086 editor

3. **Compile and Emulate**
   - Click the **"Emulate"** button (▶ icon) or press `F5`

4. **Run Program**
   - In the emulator window, click **"Run"** (▶ icon)
   - The program will start with the main menu

> **Note**: Admin password is `10`

---

## 🔐 Admin Panel Commands

When logged in as admin, you can:

| Option | Command | Description |
|--------|---------|-------------|
| 1 | View Summary | Display complete vote statistics |
| 2 | Find Winner | Calculate and announce the winner |
| 3 | Exit | Return to main menu |

---

## 💻 Technologies Used

- **8086 Assembly Language** - Core programming language
- **DOS Interrupts (INT 21H)** - Input/output operations
- **Emu8086 IDE** - Development and emulation environment

---

## 📂 Project Structure

```
x86-Assembly-Weighted-Voting-System/
│
├── 341_06_06_22101469_22201946_22301719.txt    # Main source code
└── README.md                                    # This file
```

---

## 🎓 Learning Objectives

This project demonstrates:
- Memory management in Assembly
- DOS interrupt handling
- User authentication systems
- Weighted algorithm implementation
- Menu-driven program design
- ASCII-to-numeric conversion
- Data validation techniques

---

## 📝 User ID Ranges

| User Type | ID Range | Count |
|-----------|----------|-------|
| Spectators | 101-130 | 30 users |
| Contestants | 201-220 | 20 users |
| Judges | 301-305 | 5 users |

---

## 🎯 Usage Example

```
===========================================
   FINALE VOTING SYSTEM
===========================================
1. Spectator Login
2. Contestant Login
3. Judge Login
4. Admin Panel
5. Exit
===========================================
Enter your choice: 1

Enter your ID (101-130): 105
Vote for Contestant (1/2): 1

Vote recorded successfully!
```

---

## ⚠️ Important Notes

- This is a **COM file** program (not EXE)
- Runs in **real mode** 8086 environment
- Uses **DOS interrupts** for I/O
- Password for admin access: **10**
- IDs must be within specified ranges

---

## 📜 License

**Educational Use Only**

This project is intended for learning and experimentation purposes. Feel free to use, modify, and distribute for educational objectives.

---

## 👥 Contributors

- Student ID: Prithwi Raj Saha (22101469)
- Student ID: Sujit Kumar Datta (22201946)
- Student ID: Unmme Maimuna Chaman22301719

Course: Microprocessors (CSE341)

---

## 🤝 Contributing

This is an educational project. If you'd like to suggest improvements:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request with detailed description



**Built with ❤️ using 8086 Assembly Language**
