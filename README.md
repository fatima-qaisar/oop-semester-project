# DocuVault – Text Document Snapshot Manager

[![Java](https://img.shields.io/badge/Java-ED8B00?logo=java\&logoColor=white)](https://www.java.com/)
[![JavaFX](https://img.shields.io/badge/JavaFX-0078D7?logo=javafx\&logoColor=white)](https://openjfx.io/)
[![OOP](https://img.shields.io/badge/Object--Oriented%20Programming-blue)](https://en.wikipedia.org/wiki/Object-oriented_programming)
![Status](https://img.shields.io/badge/Status-Completed-green)

A **JavaFX desktop application** for managing `.txt` documents using **snapshot-based versioning** and **visual diff comparison**.

**DocuVault** was developed as a **semester project for the Object-Oriented Programming (OOP) course**. The goal of the project is to demonstrate how core ideas behind version control systems—such as version history, comparison, and rollback—can be implemented in a simplified desktop environment using Java and JavaFX.

---

## 🔹 Overview

DocuVault allows users to create and manage plain text documents while automatically preserving their history. Every save operation generates a **full snapshot**, enabling users to review past versions, compare changes visually, and restore earlier states without losing history.

The application focuses on **clarity, correctness, and learning-oriented design** rather than production-scale optimization.

---

## 🔹 Features

* File-based user sign-up and login
* Create, edit, and save `.txt` documents
* Automatic snapshot creation on every save
* Chronological snapshot history per document
* Open older snapshots without modifying the current version
* Restore any snapshot as the active version
* Visual diff comparison:

  * **Green** highlights added text
  * **Red** highlights removed text
* User-specific storage for documents and snapshots

---

## 🔹 Technical Overview

* **Language:** Java
* **UI Framework:** JavaFX
* **Storage:** File-based persistence
* **Snapshot Strategy:** Full snapshot per save
* **Diff Algorithm:** Longest Common Subsequence (LCS)
* **User Isolation:** Separate directories per user

All runtime data is stored under the `data/` directory.

---

## 🔹 Project Structure

* `Main.java` – JavaFX application entry point and UI flow
* `UserManager.java` – Handles user registration and login
* `VersionManager.java` – Manages document snapshots and restoration
* `DiffUtil.java` – Computes and formats visual text differences
* `data/` – Generated at runtime to store users, documents, and snapshots

---

## 🔹 Screenshots

### Login Screen

![Login](screenshots/login.png)

### Editor & Snapshot Browser

![Editor](screenshots/editor.png)

### Snapshot Comparison (Diff View)

![Diff](screenshots/diff.png)

---

## 🔹 Limitations

* Supports **only `.txt` files**
* No branching, merging, or collaborative editing
* Passwords are stored in plain text
  *(kept intentionally simple for academic purposes; not suitable for real-world use)*
* Designed for learning, not production deployment

---

## 🔹 Learning Outcomes

This project helped reinforce:

* Object-Oriented Programming concepts and class design
* JavaFX-based desktop UI development
* File handling and persistence in Java
* Snapshot-based version tracking
* Implementing visual diff comparison using algorithms

---

## 🔹 Getting Started

1. Clone the repository:

```bash
git clone https://github.com/fatima-qaisar/docuvault.git
```

2. Open the project in a Java IDE with **JavaFX support**
3. Run `Main.java`
4. Sign up or log in, create a `.txt` document, edit it, browse snapshots, compare versions, or restore earlier states

---

📌 **Project Status:** Completed
📚 Maintained as a **learning reference**
🚫 Not under active development

---


