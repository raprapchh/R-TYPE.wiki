# Developer Guide & Contributing

This document outlines the development workflow, coding standards, and tools used in the R-Type project. All contributors must follow these guidelines to ensure code quality and consistency.

## 1. Development Workflow

We use a standard **Feature Branch Workflow**. Direct commits to the `main` or `dev` branches are strictly forbidden.

### Git Branching Model
* **`main`**: Stable production-ready code.
* **`dev`**: Integration branch for the next release.
* **`feat-name`**: For new features (e.g., `feat-player-movement`).
* **`fix-name`**: For bug fixes (e.g., `fix-memory-leak`).
* **`docs-name`**: For documentation updates.

### Contribution Process
1.  **Create a branch** from `dev`:
    ```bash
    git checkout dev
    git checkout -b feat-my-cool-feature
    ```
2.  **Commit often**: Write clear, atomic commits.
    * *Format*: `type: description`
    * *Example*: `feat: add interpolation component` or `fix: resolve udp socket crash`.
3.  **Push and Open a PR**: Push your branch to GitHub and open a **Pull Request (PR)** targeting `dev`.
4.  **Code Review**: At least one other team member must review the code.
5.  **Merge**: Once approved and CI passes, merge into `dev`.

---

## 2. Coding Standards

We follow modern **C++20** standards.

### Naming Conventions
* **Classes/Structs**: `PascalCase` (e.g., `GameEngine`, `PositionComponent`).
* **Methods/Functions**: `snake_case` (e.g., `update_position()`, `handle_collision()`).
* **Variables**: `snake_case` (e.g., `player_velocity`, `is_dead`).
* **Member Variables**: `snake_case` with trailing underscore (e.g., `registry_`, `mutex_`).
* **Constants/Macros**: `UPPER_CASE` (e.g., `MAX_PLAYERS`, `WINDOW_WIDTH`).

### Formatting Tools
To ensure consistent style, we use **clang-format**.
* A `.clang-format` file is provided at the root of the repository.
* **Run formatter**:
    ```bash
    clang-format -i src/**.cpp include/**.hpp
    ```

---

## 3. CI/CD Pipeline

Our GitHub Actions pipeline automatically checks every Push and Pull Request.

### Automated Checks
1.  **Build Validation**: Compiles the Server and Client on Linux (Ubuntu).
2.  **Dependency Check**: Ensures `vcpkg.json` is valid and dependencies load correctly.
3.  **Unit Tests**: Runs `Catch2` test suite.

> **Warning:** Do not modify the `.github/workflows` files unless you are the repository maintainer.

---

## Authors

**Epitech Paris**

- **Raphaël Chanliongco**
- **Hubert Touraine**
- **Jean-Baptiste Boshra**
- **Gabin Rudigoz**
- **Ylan Cuvier**
- **Swann Grandin**

---
<br>
<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/2d/Epitech.png/320px-Epitech.png" alt="Epitech Logo" width="200">
</p>