# MINI-HACKATHON-PROGRAMMING-IN-C
# FoundIt – Smart Campus Lost & Found Management System

**A menu-driven, console-based Lost & Found management application written in C.**

FoundIt helps students and campus staff record lost or found belongings and search existing reports. It runs in a terminal, uses standard C programming concepts, and saves reports locally so they can be loaded again when the program restarts.

> **Project type:** Console application  
> **Language:** C (C99 or later)  
> **Storage:** Local binary file (`items.dat`)  
> **Dependencies:** C standard library only

## Table of Contents

1. [Project Overview](#project-overview)
2. [Objectives](#objectives)
3. [Features](#features)
4. [Technology and C Concepts](#technology-and-c-concepts)
5. [Project Structure](#project-structure)
6. [Requirements](#requirements)
7. [Installation and Execution](#installation-and-execution)
8. [How to Use](#how-to-use)
9. [Sample Console Output](#sample-console-output)
10. [Data Storage](#data-storage)
11. [Program Design](#program-design)
12. [Input Validation and Error Handling](#input-validation-and-error-handling)
13. [Testing Checklist](#testing-checklist)
14. [Current Limitations](#current-limitations)
15. [Future Enhancements](#future-enhancements)
16. [Viva Preparation](#viva-preparation)
17. [Credits](#credits)

## Project Overview

On a college campus, belongings such as wallets, ID cards, books, and electronic accessories can be misplaced. A manual lost-and-found register can make it difficult to locate relevant reports quickly.

**FoundIt** provides a simple digital record system through a terminal interface. A user can report a lost or found item, view saved reports, and search by item name, category, or location. Reports are written to a local file and loaded when the application starts.

**Important:** This is a **console-based application**, not a website or graphical application. It does not require HTML, CSS, a web browser, or a network connection.

## Objectives

- Create an easy-to-use, menu-driven lost-and-found system.
- Practice C programming through a realistic campus problem.
- Organize item information with `struct` and arrays.
- Implement modular operations using functions.
- Search stored records without case sensitivity.
- Preserve records between program runs using file handling.

## Features

| Feature | Description |
| --- | --- |
| Report Lost Item | Create a report for a missing belonging. |
| Report Found Item | Create a report for an item that has been found. |
| View All Items | Display saved reports, newest first. |
| Search Items | Search by item name, category, or location, ignoring letter case. |
| Automatic Report IDs | Assign an ID based on the highest currently loaded ID. |
| Persistent Storage | Append records to `items.dat` and reload them at startup. |
| Input Validation | Reject empty required text fields and invalid numeric menu choices. |
| Storage Limit | Store up to 500 reports in memory. |

### Supported categories

1. Electronics
2. Books
3. Accessories
4. ID Cards
5. Other

Each report contains an ID, report type (`Lost` or `Found`), item name, category, location, and description.

## Technology and C Concepts

**Technology:** C language, terminal input/output, and binary file storage.

| C concept | Application in FoundIt |
| --- | --- |
| Structures | `Item` groups the fields of each report. |
| Arrays | `items[MAX_ITEMS]` holds loaded reports in memory. |
| Functions | Separate reporting, searching, display, storage, and input tasks. |
| Loops | Repeat the main menu and traverse records. |
| `switch` and `if` | Select menu actions and check conditions. |
| Strings | Store names, locations, categories, and descriptions. |
| Pointers | Pass item addresses to helper functions. |
| File handling | Use `fopen`, `fread`, `fwrite`, and `fclose`. |
| Character handling | Use `tolower` for case-insensitive search. |

## Project Structure

```text
FoundIt/
├── FoundIt_Console.c    # Complete console-based C source code
├── README.md            # Project documentation
└── items.dat            # Created automatically after a successful report
```

The executable (`FoundIt` or `FoundIt.exe`) is created when the program is compiled. It is not required in the source repository.

## Requirements

- A C compiler supporting **C99 or later**, such as GCC or Clang.
- A terminal or command prompt.
- Windows, Linux, or macOS with a compatible C compiler.
- Permission to create and update a file in the current working directory.

No third-party libraries, databases, or internet connection are required.

## Installation and Execution

### 1. Obtain the source code

Place `FoundIt_Console.c` in your project folder. Open a terminal in that folder.

### 2. Compile

**Windows (GCC / MinGW):**

```bash
gcc -std=c99 -Wall -Wextra FoundIt_Console.c -o FoundIt.exe
```

**Linux / macOS (GCC or Clang):**

```bash
gcc -std=c99 -Wall -Wextra FoundIt_Console.c -o FoundIt
```

### 3. Run

**Windows Command Prompt:**

```cmd
FoundIt.exe
```

**Windows PowerShell:**

```powershell
.\FoundIt.exe
```

**Linux / macOS:**

```bash
./FoundIt
```

**Using an IDE:** Open `FoundIt_Console.c` in a C-compatible IDE such as Code::Blocks or VS Code configured with a compiler, then build and run the program. Ensure the program's working directory is where you expect `items.dat` to be saved.

## How to Use

When the program starts, it loads any existing records from `items.dat` and displays five choices:

| Choice | Action |
| --- | --- |
| `1` | Report Lost Item |
| `2` | Report Found Item |
| `3` | View All Items |
| `4` | Search Items |
| `5` | Exit |

### Report a lost or found item

1. Choose `1` for a lost item or `2` for a found item.
2. Enter the item name.
3. Select a category from `1` to `5`.
4. Enter the location.
5. Enter a description.
6. After successful file storage, the program displays the assigned report ID.

### View all reports

Choose `3` to display every loaded report, newest first, with its full details and the total number of reports.

### Search reports

Choose `4` and enter a search term, such as `wallet`, `Electronics`, or `library`. The program checks the item name, category, and location fields. Matching is case-insensitive and supports partial text.

### Exit

Choose `5` to close the program. Successfully saved reports remain in `items.dat` for later sessions.

## Sample Console Output

The following is an **illustrative session**; report IDs depend on previously saved data.

```text
========================================
        FOUNDIT - LOST & FOUND
          CAMPUS MANAGEMENT
========================================
1. Report Lost Item
2. Report Found Item
3. View All Items
4. Search Items
5. Exit
========================================
Enter your choice: 1

========== REPORT Lost ITEM ==========
Item name: Black Wallet
Categories: 1. Electronics  2. Books  3. Accessories  4. ID Cards  5. Other
Enter your choice: 3
Location: College Library
Description: Black leather wallet

Report submitted successfully! Your report ID is #1.
```

Example search:

```text
========== SEARCH ITEMS ==========
Enter item name, category, or location: wallet
----------------------------------------
Report ID   : #1
Report Type : Lost
Item Name   : Black Wallet
Category    : Accessories
Location    : College Library
Description : Black leather wallet

Matching reports: 1
```

## Data Storage

The program uses a local binary file called **`items.dat`**.

- At startup, `loadItems()` reads records from the file into the `items` array.
- After a report is entered, `saveItem()` opens the file in append-binary mode (`"ab"`) and writes one `Item` structure.
- The program adds a report to the in-memory array only after a successful write.
- The file is created automatically when the first report is successfully saved.
- The file is stored relative to the **current working directory**, which may differ from the source file's folder in some IDEs.
- If the file does not exist at startup, the application begins with zero reports.

**Do not edit `items.dat` as a text file.** It contains binary representations of C structures, not human-readable CSV or JSON. Its format is not guaranteed to be portable between different compiler, architecture, or structure-layout configurations. Keep a backup before changing the structure definition or rebuilding with a substantially different toolchain.

**Capacity:** `MAX_ITEMS` is set to `500`. The application loads at most 500 records and does not allow additional reports once that in-memory limit is reached.

## Program Design

### Data model

```c
typedef struct {
    int id;
    char type[20];
    char name[100];
    char category[60];
    char location[100];
    char description[300];
} Item;
```

### Main functions

| Function | Responsibility |
| --- | --- |
| `main()` | Load saved reports, display the menu, and dispatch choices. |
| `readLine()` | Read required text input and reject blank/whitespace-only values. |
| `menuChoice()` | Accept only an integer within the allowed range. |
| `containsIgnoreCase()` | Check for a case-insensitive substring match. |
| `loadItems()` | Load binary records from disk into memory. |
| `saveItem()` | Append one binary record to disk. |
| `showItem()` | Print a report's details. |
| `reportItem()` | Collect report data, assign an ID, and save it. |
| `viewItems()` | Print all loaded reports in reverse insertion order. |
| `searchItems()` | Find reports matching name, category, or location. |

### Program flow

```text
Start
  |
  v
Load items.dat (if present)
  |
  v
Display Main Menu
  |
  +--> 1: Report Lost Item  --> Input --> Save --> Menu
  |
  +--> 2: Report Found Item --> Input --> Save --> Menu
  |
  +--> 3: View All Items    --> Display -----> Menu
  |
  +--> 4: Search Items      --> Search ------> Menu
  |
  +--> 5: Exit
```

## Input Validation and Error Handling

The application includes these checks:

- Menu input must be a valid integer in the displayed range.
- Required text inputs cannot be empty or contain only spaces/tabs.
- Overlong input lines are consumed so leftover characters do not become the next answer.
- The program checks whether a record can be written to disk.
- It prevents creating a new report after 500 loaded records.
- It displays a message when no reports or no search matches exist.

**Note:** The program does not currently provide advanced validation, user accounts, duplicate detection, or recovery from a damaged binary file.

## Testing Checklist

Use the following checklist when demonstrating or testing the project:

- [ ] The program compiles and opens the main menu.
- [ ] Invalid menu input is rejected.
- [ ] A lost-item report can be saved.
- [ ] A found-item report can be saved.
- [ ] All five categories can be selected.
- [ ] Viewing all reports displays the saved details.
- [ ] Searching by item name works.
- [ ] Searching by category works.
- [ ] Searching by location works.
- [ ] Search is case-insensitive.
- [ ] A search with no matches displays a helpful message.
- [ ] Records remain available after exiting and restarting.
- [ ] Choosing `5` exits normally.

For a fresh demonstration, run the program in a new folder without an existing `items.dat` file. Back up any existing data before deleting or moving it.

## Current Limitations

- This is a single-user, local terminal program.
- It stores a maximum of 500 reports in memory.
- It does not edit or delete existing reports.
- It does not automatically match lost reports with found reports.
- It does not authenticate owners or manage item handover.
- It does not store contact details, images, or dates.
- It uses a compiler-dependent binary storage format.
- Search covers item name, category, and location, **not** description or report ID.

## Future Enhancements

Possible extensions include:

1. Edit or delete reports with confirmation.
2. Add report dates and contact information.
3. Match lost and found reports using keywords and categories.
4. Mark items as returned or claimed.
5. Search by report ID and description.
6. Export reports to CSV for easier sharing.
7. Add an administrator login and audit history.
8. Replace raw binary records with a more portable data format.

These are **proposed features**, not functionality included in the current code.

## Viva Preparation

**Q1. What is the aim of FoundIt?**  
To provide a simple console-based system for recording, viewing, and searching campus lost-and-found reports.

**Q2. Is the project console-based or web-based?**  
It is fully console-based. Users interact through a numbered menu in the terminal.

**Q3. Why use a structure?**  
An `Item` structure groups related fields such as ID, name, category, location, and description into one record.

**Q4. Why use file handling?**  
Without file handling, records stored only in memory would disappear when the program exits. The binary file preserves successfully saved reports between sessions.

**Q5. Which file modes are used?**  
`"rb"` reads existing binary records, and `"ab"` appends new binary records.

**Q6. How does searching work?**  
The program loops through loaded reports and checks whether the search term appears in the name, category, or location, without considering uppercase/lowercase differences.

**Q7. How are report IDs assigned?**  
The program finds the highest ID among loaded reports and adds one.

**Q8. What happens when the user enters an invalid menu choice?**  
The program displays an error and asks for another number within the allowed range.

**Q9. What is the maximum number of reports?**  
The current limit is 500, defined by `MAX_ITEMS`.

**Q10. Which core C concepts does the project demonstrate?**  
Structures, arrays, functions, loops, conditional statements, strings, pointers, and binary file handling.

## Credits

**Project:** FoundIt – Smart Campus Lost & Found Management System  
**Purpose:** Educational C programming project  
**Author:** Add your name, roll number, course, and institution before submission.

---

*FoundIt demonstrates how fundamental C programming concepts can be combined to solve a practical campus record-management problem.*
