# Custom Kile Development Guide

This repository contains a customized version of the KDE Kile LaTeX editor, updated with workflow-enhancing features.

## Implemented Custom Features

### 1. Dynamic File Browser Updates
* **Active Document Syncing**: The sidebar's "Open File" browser automatically navigates to the directory containing the currently active LaTeX document when switching tabs or opening files.
* **Open Folder... Action**: Adds a **File > Open Folder...** menu option to choose a directory directly, focus it in the sidebar browser, and automatically switch to the "Open File" tab.

### 2. Two-way Double-Click Navigation (LaTeX ⟷ PDF)
* **PDF ➔ LaTeX Double-Click (SyncTeX Inverse Search)**:
  Double-clicking text in the PDF preview pane automatically moves the cursor to the corresponding line in the LaTeX source editor.
* **LaTeX ➔ PDF Double-Click (Forward Search)**:
  Double-clicking inside the LaTeX editor (without holding modifier keys) triggers a Forward Search to locate and highlight the same spot in the PDF previewer.

---

## File Modifications Summary

* **`src/kile.h` & `src/kile.cpp`**: Added directory updater `updateFileBrowserDirectory`, `slotOpenFolder` slot, menu action connection, and dynamic view tab triggers.
* **`src/kileui.rc`**: Added `file_open_folder` menu action UI mapping.
* **`src/kileviewmanager.cpp`**: Implemented `ViewerEventFilter` to capture mouse double-clicks on the Okular viewer part and simulate a `Shift + Click` event.
* **`src/eventfilter.cpp`**: Intercepted editor double-clicks to call the forward search launcher.

---

## Build & Installation Guide

### 1. Install Dependencies (Ubuntu)
```bash
sudo apt update
sudo apt install -y extra-cmake-modules \
                    libkf6coreaddons-dev libkf6config-dev libkf6parts-dev libkf6texteditor-dev \
                    libkf6crash-dev libkf6dbusaddons-dev libkf6iconthemes-dev libkf6textwidgets-dev \
                    okular-dev qt6-base-dev qt6-5compat-dev cmake ninja-build build-essential
```

### 2. Compile
Create a build directory and run CMake + Make:
```bash
mkdir -p build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/kile-install -DCMAKE_BUILD_TYPE="Debug"
make -j$(nproc)
```

### 3. Install & Run
To install locally:
```bash
make install
```
To run the newly compiled version:
```bash
XDG_DATA_DIRS=$HOME/kile-install/:$XDG_DATA_DIRS $HOME/kile-install/bin/kile
```
If you want to install system-wide under `/usr/local` (requires sudo):
```bash
sudo make install
kile
```
