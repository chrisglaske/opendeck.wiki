OpenDeck is built with a modular, functional architecture designed for extensibility.

### 🏗️ Directory Breakdown
| File | Role |
| :--- | :--- |
| `globals.js` | Core state (`projects`, `slides`) and app bootstrapping. |
| `storage.js` | LocalStorage CRUD operations and error handling. |
| `editor.js` | The rendering engine for both UI forms and slide HTML. |
| `ui.js` | Controls the Dashboard, Template Modal, and Theme Settings. |
| `export.js` | Compilers for PPTX, PDF, and HTML standalone files. |

### 🛠️ Adding a New Slide Template
To add a custom template, follow these four steps:

1. **Register the Slide**: In `editor.js`, add your template type to the `addSlide(type)` function to define its default data structure.
2. **Define UI Entry**: Add an `onclick="addSlide('your_type')"` button in the `templateModal` within `index.html`.
3. **Write the Renderer**: In `editor.js`, update `generateSlideHTML(slide)` with a new `else if` block to define your slide's layout.
4. **Export Logic**: In `export.js`, update `exportToPPTX()` to define how your new template should map to PowerPoint shapes.

### 🎨 Customizing the Theme
Global themes are managed via CSS Variables. You can modify default values in `styles.css` or use the `updateGlobalSetting` function in `ui.js` to change them programmatically.