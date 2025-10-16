```bash
# ============================================================
#  x86-Assembly-Weighted-Voting-System
# ============================================================

# DESCRIPTION:
#   A command-line simulation of a weighted voting system
#   for a competition's finale round using 8086 Assembly Language.
#   Demonstrates basic Assembly concepts such as data structures,
#   DOS interrupts (INT 21H), user authentication, and weighted logic.

# ============================================================
#  FEATURES
# ============================================================

# User Roles & Authentication:
#   Spectator (Audience): Login IDs 101–130
#   Other Contestant: Login IDs 201–220
#   Judge: Login IDs 301–305
#   Admin: Protected by password 10

# Weighted Voting Logic:
#   Spectator Vote Weight  = 1 point
#   Contestant Vote Weight = 2 points
#   Judge Vote Weight      = 3 points

# Admin Panel:
#   - Shows full summary of votes
#   - Declares winner based on highest weighted vote count

# ============================================================
#  PROGRAM ARCHITECTURE
# ============================================================

# Memory Model:
#   .MODEL SMALL

# Sections:
#   .DATA  → Variables, login arrays, counters, message strings
#   .CODE  → Execution logic, menu handlers, I/O operations

# ============================================================
#  KEY PROCEDURES
# ============================================================

# MainMenu:
#   Displays the main menu and role selection options.

# SpectatorSection / ContestantSection / JudgesSection:
#   Handles user ID input and validation.

# VoteSpectator / VoteContestant / VoteJudge:
#   Records votes and applies respective weights.

# AdminSection / AdminMenu:
#   Authenticates admin and provides options for ShowSummary and FindWinner.

# DisplayNumber:
#   Converts numeric values (AX) into ASCII for output.

# ============================================================
#  HOW TO COMPILE AND RUN (Emu8086)
# ============================================================

# Step 1: Open Project
Emu8086 → File → New → COM file

# Step 2: Paste the Source Code
Copy contents of file:
341_06_06_22101469_22201946_22301719.txt
Paste into the Emu8086 editor.

# Step 3: Compile and Emulate
Click “Emulate” (▶ icon or press F5)

# Step 4: Run Program
In the emulator window → Click “Run” (▶ icon again)

# NOTE:
#   Admin Password = 10
#   Program will start with the main menu.

# ============================================================
#  ADMIN PANEL COMMANDS
# ============================================================

# View vote summary:
AdminMenu → Option 1

# Find winner:
AdminMenu → Option 2

# Exit admin panel:
AdminMenu → Option 3

# ============================================================
#  TECHNOLOGIES USED
# ============================================================
#   - 8086 Assembly Language
#   - DOS Interrupts (INT 21H)
#   - Emu8086 IDE

# ============================================================
#  LICENSE
# ============================================================
#   Educational purpose only.
#   Use freely for learning and experimentation.


```
