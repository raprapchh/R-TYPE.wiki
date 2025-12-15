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

Our GitHub Actions pipeline (`r-type ci`) automatically enforces quality standards on every Push and Pull Request targeting `main` or `dev`.

### Automated Jobs

The pipeline executes the following jobs in order:

1.  **Commit Message Check** (`commitlint`):
    * Validates that commit messages follow the **Conventional Commits** specification.
    * **Requirement**: Messages must follow the format `type: description` (e.g., `feat: add player movement`, `fix: resolve crash`).
    * This ensures a clean and readable git history.

2.  **Code Formatting** (`clang_format`):
    * Checks all C++ source files (`.cpp`, `.hpp`, etc.) against the project's style rules.
    * **Action**: If this job fails, run `clang-format -i` locally on your modified files before pushing.

3.  **Build Validation** (`build`):
    * Runs only if the previous checks pass.
    * Bootstraps **Vcpkg** and installs required system dependencies (SFML, OpenAL, etc.).
    * Configures and compiles the project in **Release** mode on **Ubuntu** to ensure the codebase is stable and error-free.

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