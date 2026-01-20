# DocuVault – Text Document Version Manager

**A JavaFX-based desktop application for managing and versioning `.txt` documents.**
Built as a **semester project for the Object-Oriented Programming (OOP) course**, DocuVault demonstrates **object-oriented programming principles**, **JavaFX UI development**, and **file-based version control**. This project is **completed and maintained as a learning reference**.

---

## 🔹 Project Overview

DocuVault is a **snapshot-based version control system** for plain text files. It allows users to **safely track changes** in their documents, maintain a **full version history**, and easily revert to previous versions.

Key functionalities of the application:

* Automatically creates a **full snapshot** of a document whenever it is saved.
* Allows users to **view all saved versions** of a document in chronological order.
* Enables opening and reviewing older versions without modifying the current document.
* Provides a **visual diff** highlighting changes: added text in green, deleted text in red.
* Supports **file-based storage per user**, keeping documents and versions organized separately.

This project demonstrates how OOP concepts can be applied to build a **functional desktop application** with a clear UI and practical version control features.

---

## 🔹 Key Features

* **User Authentication:** File-based sign-up and login; each user has their own workspace.
* **Document Management:** Add new `.txt` files, edit them, and save changes.
* **Automatic Snapshot Creation:** Every save generates a new full version of the document.
* **View Version History:** See all snapshots of a document and open previous versions.
* **Revert Documents:** Restore any previous version as the current document; a new version is automatically created to preserve history.
* **Visual Diff Comparison:** Easily identify added and deleted content between versions.
* **Organized Storage:** All data (users, documents, and versions) is stored in the `data/` directory.

---

## 🔹 Technical Details

* **Language:** Java
* **UI Framework:** JavaFX
* **Persistence:** File-based storage (`data/` directory)
* **Versioning:** Full snapshot per save (no incremental tracking)
* **Comparison Logic:** Line/word-based diff using **Longest Common Subsequence (LCS)**
* **User Separation:** Each user has their own folder for documents and versions

---

## 🔹 Project Structure

* `Main.java` – JavaFX GUI with login, editor, and version history screens
* `VersionManager.java` – Handles snapshot creation, version storage, and retrieval
* `UserManager.java` – Manages file-based user authentication and registration
* `DiffUtil.java` – Generates colored text for diff comparison (added/deleted lines)
* `data/` – Runtime-generated folder storing user accounts, documents, and snapshots

---

## 🔹 Project Screenshot

Replace the placeholders with your actual screenshots:

**Login Screen**
![Login Screen](path/to/login-screenshot.png)

**Editor & File Explorer**
![Editor Screen](path/to/editor-screenshot.png)

**Version History & Diff Comparison**
![History & Diff](path/to/history-diff-screenshot.png)

> Tip: Store screenshots in a `screenshots/` folder for neat organization.

---

## 🔹 Limitations

* Supports only `.txt` files
* No branching, merging, or collaborative editing
* Simple, tightly-coupled architecture designed for learning
* Not intended for production use

---

## 🔹 Learning Outcomes

This project allowed me to practice and demonstrate:

* Object-Oriented Programming principles (encapsulation, modularity, class design)
* JavaFX UI development (layouts, controls, event handling)
* File handling, persistence, and directory management in Java
* Snapshot-based versioning and visual diff comparison
* Building a **complete, functional desktop application** from scratch

---

## 🔹 Getting Started

1. Clone the repository:

   ```bash
   git clone <repo-url>
   ```
2. Open the project in a Java IDE (with JavaFX support)
3. Run `Main.java` to start the application
4. Sign up or log in, add a `.txt` document, edit it, **view version history**, compare changes, or revert to previous versions

---

## 🔹 Project Status

✔ Completed
📌 Maintained as a **learning reference**
🚫 Not actively developed further
