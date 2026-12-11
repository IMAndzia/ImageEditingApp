# ImageEditingApp
A desktop image editing application built with **Python** and **PyQt5** for the graphical user interface, paired with **Pillow (`PIL`)** for image loading, manipulation, and saving.


## About PhotoQt

**PhotoQt** is a desktop image editing application built in **Python** using **PyQt5** for the graphical user interface and **Pillow (PIL)** for image loading, enhancement, filtering, and saving.

### Goals
- Select a folder and choose an image from the file list
- Apply image filters and enhancements
- Edit photos (such as rotation, mirroring, black-and-white conversion, sharpening, color/saturation, contrast, and blur)
- Save edited versions while keeping original files intact

### Layout & UI Structure
The interface is organized using nested layouts (`QHBoxLayout` and `QVBoxLayout`) to separate controls from the image preview:
- **Left Column (`QVBoxLayout`):** Folder selection button, image file list (`QListWidget`), filter dropdown (`QComboBox`), and editing action buttons
- **Right Column (`QVBoxLayout` / preview pane):** Displays the selected and edited image (`QLabel` + `QPixmap`)

### Modules & How They Work Together
- **PyQt5:** Handles the main window, widgets (`QPushButton`, `QListWidget`, `QComboBox`, `QLabel`), folder selection dialogs (`QFileDialog`), and layout management.
- **Pillow (`PIL`):** Imported selectively for image processing:
  - `Image`: Opens, copies, transposes/mirrors, converts (such as `"L"` for black-and-white), and saves image files.
  - `ImageFilter`: Provides built-in filter constants (such as `SHARPEN` and `BLUR`).
  - `ImageEnhance`: Adjusts image properties such as color/saturation and contrast.
- **`os`:** Navigates directories (`os.listdir`, `os.path.join`, `os.mkdir`, `os.path.exists`) to filter supported image files by extension and manage saved outputs.

### Key Concepts Used
- **Directory & File Filtering:** Scans a chosen folder via `QFileDialog.getExistingDirectory()`, filters matching image extensions, and populates the `QListWidget`.
- **Consistent Edit & Preview Pipeline:** After applying an edit to an image, the app saves the result (`save_image`), builds the output path with `os.path.join` (into the `edits/` folder), and refreshes the displayed image (`show_image`).
- **Lambda Functions & Dictionaries:** Uses anonymous (`lambda`) functions paired with dictionary lookups to map filter/dropdown options cleanly to editing actions.
