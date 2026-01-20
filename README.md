# DocuVault – Text Document Snapshot Manager

[![Java](https://img.shields.io/badge/Java-ED8B00?logo=java\&logoColor=white)](https://www.java.com/)
[![JavaFX](https://img.shields.io/badge/JavaFX-0078D7?logo=javafx\&logoColor=white)](https://openjfx.io/)
[![OOP](https://img.shields.io/badge/Object--Oriented%20Programming-blue)](https://en.wikipedia.org/wiki/Object-oriented_programming)
[![Status](https://img.shields.io/badge/Status-Learning%20Reference-green)](https://github.com/fatima-qaisar/docuvault)

*JavaFX desktop application for managing `.txt` documents with snapshot versioning and visual diff comparison.*

**DocuVault** is a **JavaFX-based desktop application** developed as a **semester project for the Object-Oriented Programming (OOP) course**. It demonstrates **object-oriented programming principles**, **JavaFX UI development**, and **file-based snapshot management**. This project is **completed and maintained as a learning reference**, showcasing how to build a functional desktop application from scratch.

---

## 🔹 Project Overview

DocuVault allows users to manage plain text documents by creating **full snapshots** whenever a document is saved. Users can **browse snapshot history**, **compare changes visually**, and **revert to previous snapshots** with ease.

Key functionalities include:

* Automatic snapshot creation for every save
* Viewing all snapshots of a document in chronological order
* Opening and reviewing older snapshots without altering the current version
* Visual diff highlighting: **green** for added text, **red** for deleted text
* User-specific file storage for documents and snapshots

---

## 🔹 Key Features

* **User Authentication:** File-based sign-up and login for individual users
* **Document Management:** Add, edit, and save `.txt` documents
* **Snapshot Creation:** Every save generates a full snapshot automatically
* **Snapshot History:** Browse and open previous snapshots
* **Revert Documents:** Restore any snapshot as the current version, creating a new snapshot to preserve history
* **Visual Diff:** Highlight added and deleted content between snapshots
* **Organized Storage:** All files stored under the `data/` directory per user

---

## 🔹 Technical Details

* **Language:** Java
* **UI Framework:** JavaFX
* **Persistence:** File-based storage (`data/` directory)
* **Snapshots:** Full snapshot per save (no incremental tracking)
* **Comparison Logic:** Line/word-based diff using **Longest Common Subsequence (LCS)**
* **User Separation:** Each user has a dedicated folder for documents and snapshots

---

## 🔹 Project Structure

* `Main.java` – JavaFX GUI with login, editor, and snapshot browsing screens
* `VersionManager.java` – Handles snapshot creation, version storage, and retrieval
* `UserManager.java` – Manages file-based user authentication and registration
* `DiffUtil.java` – Generates colored text for diff comparison
* `data/` – Runtime-generated folder storing users, documents, and snapshots

---

## 🔹 Project Screenshots

**Login Screen**
![Login](screenshots/login.png)

**Editor & Snapshot Browser**
![Editor](screenshots/editor.png)

**Snapshot Comparison (Diff View)**
![Diff](screenshots/diff.png)

---

## 🔹 Limitations

* Supports **only `.txt` files**
* No branching, merging, or collaborative editing
* File-based login system with passwords stored in plain text
* Simple architecture designed for learning purposes
* Not intended for production use

---

## 🔹 Learning Outcomes

By building this project, I practiced and demonstrated:

* Object-Oriented Programming principles (modularity, encapsulation, class design)
* JavaFX UI development (layouts, controls, events)
* File handling, persistence, and directory management in Java
* Snapshot-based document tracking and visual diff comparison
* Building a **complete, functional desktop application** from scratch

---

## 🔹 Getting Started

1. Clone the repository:

```bash
git clone https://github.com/fatima-qaisar/docuvault.git
```

2. Open the project in a Java IDE with **JavaFX support**
3. Run `Main.java` to start the application
4. Sign up or log in, add a `.txt` document, edit it, browse snapshots, compare changes, or revert to a previous snapshot

---

## 🔹 Project Status

![Status](https://img.shields.io/badge/Status-Completed-green)
📌 Maintained as a **learning reference**
🚫 Not actively developed further


