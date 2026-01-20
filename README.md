# DocuVault – Text Document Snapshot Manager

**A JavaFX-based desktop application for managing and tracking changes in `.txt` documents.**
Built as a **semester project for the Object-Oriented Programming (OOP) course**, DocuVault demonstrates **object-oriented programming principles**, **JavaFX UI development**, and **file-based snapshot management**. This project is **completed and maintained as a learning reference**.

---

## 🔹 Project Overview

DocuVault allows users to manage plain text documents by creating **full snapshots** whenever a document is saved. Users can browse previous snapshots, compare differences visually, and revert to earlier states.

Key functionalities:

* Automatic snapshot creation on every save
* View all saved snapshots of a document
* Open and review older snapshots without modifying the current version
* Visual diff highlighting added (green) and deleted (red) text
* User-specific file storage for documents and snapshots

---

## 🔹 Key Features

* **User Authentication:** File-based sign-up and login for individual users
* **Document Management:** Add, edit, and save `.txt` documents
* **Snapshot Creation:** Every save generates a full snapshot
* **Snapshot History:** Browse and open previous snapshots
* **Revert Documents:** Restore any snapshot as the current document
* **Visual Diff:** Highlight added and deleted content between snapshots
* **Organized Storage:** All files stored in the `data/` directory

---

## 🔹 Technical Details

* **Language:** Java
* **UI Framework:** JavaFX
* **Persistence:** File-based storage (`data/` directory)
* **Versioning:** Full snapshot per save
* **Comparison Logic:** Line/word-based diff using Longest Common Subsequence (LCS)
* **User Separation:** Each user has a separate folder for documents and snapshots

---

## 🔹 Project Structure

* `Main.java` – JavaFX GUI with login, editor, and snapshot screens
* `VersionManager.java` – Handles snapshot creation and retrieval
* `UserManager.java` – Manages file-based user authentication
* `DiffUtil.java` – Generates colored text for diff comparison
* `data/` – Runtime-generated folder storing users, documents, and snapshots

---

## 🔹 Limitations

* Supports **only `.txt` files**
* No branching, merging, or collaborative editing
* Login system is file-based and stores passwords in plain text
* Simple architecture designed for learning purposes
* Not intended for production use

---

## 🔹 Learning Outcomes

* Object-Oriented Programming principles (modularity, encapsulation, class design)
* JavaFX UI development (layouts, controls, events)
* File handling, persistence, and directory management
* Snapshot-based document tracking and visual diff comparison
* Building a **complete, functional desktop application** from scratch

---

## 🔹 Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/fatima-qaisar/simple-document-snapshot-manager.git
   ```
2. Open the project in a Java IDE with JavaFX support
3. Run `Main.java` to start the application
4. Sign up or log in, add a `.txt` document, edit it, browse snapshots, compare changes, or revert to previous versions

---

## 🔹 Project Status

✔ Completed
📌 Maintained as a **learning reference**
🚫 Not actively developed further
