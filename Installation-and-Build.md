# Installation & Build Guide

This project is built using **CMake** and **Vcpkg** to ensure a fully self-contained development environment. It does not require manual installation of third-party libraries (like SFML or Asio) on your system, as the build system handles them automatically.

## Prerequisites

Before starting, ensure your **Linux** environment has the following standard tools installed:

* **C++ Compiler**: GCC or Clang (supporting C++20 standard).
* **CMake**: Version 3.20 or higher.
* **Git**: Version control system.
* **Vcpkg requirements**: `curl`, `zip`, `unzip`, `tar` (required for Vcpkg to bootstrap itself).

> **Note:** You do **not** need to install SFML, Asio, or EnTT system-wide.

## Quick Start (Linux)

We provide a helper script to configure and build the project in a single command.

### 1. Clone the repository
```bash
git clone git@github.com:EpitechPGE3-2025/G-CPP-500-PAR-5-2-rtype-3.git
cd G-CPP-500-PAR-5-2-rtype-3
````

### 2\. Setup Vcpkg

If you haven't cloned Vcpkg yet, get it and bootstrap it at the root of the project:

```bash
git clone [https://github.com/microsoft/vcpkg.git](https://github.com/microsoft/vcpkg.git)
./vcpkg/bootstrap-vcpkg.sh
```

### 3\. Build the project

Make the build script executable and run it:

```bash
chmod +x build.sh
./build.sh
```

*Note: The first compilation might take a few minutes as Vcpkg needs to download and compile the dependencies from source. Subsequent builds will be incremental and fast.*

## Manual Compilation

If you prefer running CMake commands manually or want to configure specific flags:

```bash
# 1. Configure the project
# (We explicitly point to the Vcpkg toolchain file)
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_TOOLCHAIN_FILE=./vcpkg/scripts/buildsystems/vcpkg.cmake

# 2. Compile
cmake --build build --parallel
```

## Running the Game

After a successful build, the binaries are generated in the root directory (or `build/` depending on your CMake configuration):

### 1\. Start the Server

The server manages the game state and synchronization. Run it first.

```bash
./r-type_server [port]
```

*(Default port is 4242)*

### 2\. Start the Client

Launch the client to connect to the server.

```bash
./r-type_client [ip] [port]
```

## Cleaning the project

To remove all build artifacts and start fresh:

```bash
rm -rf build/
```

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