# AI_JsonViewer

<div align="center">

**Your Personal AI Chat Archive — Runs Entirely in Your Browser**

<img width="2560" height="1600" alt="Screenshot 1" src="https://github.com/user-attachments/assets/5afdd849-d0a2-4f4a-a747-f760b109e155" />

</div>

---

## ✨ Features

### 📥 Smart Import
- Automatic platform detection (ChatGPT, Claude, ChatGLM, Qwen, Mistral, generic formats)
- Import preview with conversation count and titles
- Manual platform override option
- Multi-file import support

<img width="2560" height="1600" alt="Screenshot 2" src="https://github.com/user-attachments/assets/63180cc6-09d5-49f0-b6b2-f985ac4bad84" />

### 🗂️ Organization
- Nested folder structure
- Colored tags for conversations
- Pin important conversations
- Full-text search across all content

<img width="2560" height="1600" alt="Screenshot 3" src="https://github.com/user-attachments/assets/dada9919-ac17-47f1-b672-3e7279aa82cc" />

### 💬 Conversation Tools
- Beautiful chat bubble interface
- Edit, add, or delete messages
- Color-code individual messages
- Emoji reactions
- Star ratings (1–5)
- Sticky notes per conversation
- Auto-collapse long messages

<img width="2560" height="1600" alt="Screenshot 4" src="https://github.com/user-attachments/assets/c688f372-3a58-4813-b632-47349e00ce06" />

<img width="2560" height="1600" alt="Screenshot 5" src="https://github.com/user-attachments/assets/062fe6b3-aa62-40c6-abd9-1b6ddbec04be" />

### 📤 Export Options
- Markdown
- Joplin
- JSON
- Plain text
- CSV (Excel)
- PDF (via print)
- Share as text or file

### 📊 Analytics
- GitHub-style activity heatmap
- 30-day activity chart
- Message distribution (user vs assistant)
- Hourly activity heatmap
- Conversation statistics

<img width="2560" height="1600" alt="Screenshot 6" src="https://github.com/user-attachments/assets/c0a4154d-74a0-4f92-8f62-0168c4fa27dc" />

<img width="2560" height="1600" alt="Screenshot 7" src="https://github.com/user-attachments/assets/641404af-c335-4d4d-90af-a181b27836ac" />

### 🔐 Privacy & Security
- All data stored locally (LocalStorage)
- App-wide password lock
- Per-conversation locks
- No external servers or tracking

### 🎨 Customization
- 10 built-in themes (Dark, Light, AMOLED, Sepia, Nord, Dracula, Solarized, Gruvbox, Tokyo Night, Pixel)
- Theme editor with color picker
- Custom CSS support
- Arabic & English fonts (Cairo, Amiri, Inter, JetBrains Mono, and more)
- Adjustable font size and line spacing
- Custom background images

<img width="2560" height="1600" alt="Screenshot 8" src="https://github.com/user-attachments/assets/9ba8e8ad-d6dd-4cef-a630-a6464b1b6d71" />

<img width="2560" height="1600" alt="Screenshot 9" src="https://github.com/user-attachments/assets/c95b1d38-21d8-4c63-9426-896267de71d5" />

### ⚡ Productivity
- Built-in Pomodoro timer
- Focus mode for distraction-free reading
- Quick Switcher (Ctrl+K)
- Undo/Redo support
- Trash bin with recovery
- Duplicate detection
- Prompt library
- Keyboard shortcuts
- RTL/LTR language support

<img width="2560" height="1600" alt="Screenshot 10" src="https://github.com/user-attachments/assets/6befac7d-dace-4e03-92b5-864a6e06637f" />

<img width="2560" height="1600" alt="Screenshot 11" src="https://github.com/user-attachments/assets/6be23a02-7bac-4cfc-9791-a819cac473cc" />

<img width="2560" height="1600" alt="Screenshot 12" src="https://github.com/user-attachments/assets/4cf6558e-8f6c-44a2-85a4-6f5b2b049c83" />

---

## 🚀 Getting Started

### Option 1: Open Directly
Simply open `index.html` in any modern browser.

### Option 2: Serve Locally (Recommended)
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

---

## 📁 Project Structure

```
├── index.html          # Main HTML file
├── css/
│   ├── base.css        # Variables & resets
│   ├── layout.css      # App layout & sidebar
│   ├── components.css  # UI components
│   ├── responsive.css  # Media queries & mobile
│   └── pixel.css       # Retro pixel theme
└── js/
    ├── main.js         # App entry point & routing
    ├── state.js        # State management & persistence
    ├── conversations.js # Conversation operations
    ├── folders.js      # Folder management
    ├── markdown.js     # Markdown renderer
    ├── helpers.js      # Utility functions
    ├── icons.js        # Icon system
    ├── adapters/       # Platform-specific parsers
    │   ├── index.js    # Adapter registry
    │   ├── chatgpt.js  # ChatGPT format
    │   ├── claude.js   # Claude format
    │   ├── chatglm.js  # ChatGLM format
    │   ├── qwen.js     # Qwen format
    │   ├── mistral.js  # Mistral format
    │   ├── deepseek.js # DeepSeek (WIP)
    │   ├── general.js  # Generic format
    │   └── utils.js    # Shared adapter utilities
    ├── features/       # Feature modules
    │   ├── analytics.js
    │   ├── charts.js
    │   ├── pomodoro.js
    │   ├── security.js
    │   └── theme-editor.js
    ├── ui/             # UI components
    │   ├── modals.js
    │   ├── pickers.js
    │   └── sidebar.js
    └── views/          # Page views
        ├── chat.js
        ├── folder.js
        ├── home.js
        └── tasks.js
```

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+K` | Quick Switcher |
| `Ctrl+F` | Search |
| `Ctrl+H` | Go Home |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+Shift+T` | New Task |
| `Ctrl+B` | Toggle Sidebar |
| `Esc` | Close Modal |

---

## 🌐 Supported Platforms

| Platform | Status |
|---|---|
| ChatGPT | ✅ Supported |
| Claude | ✅ Supported |
| ChatGLM | ✅ Supported |
| Qwen | ✅ Supported |
| Mistral | ✅ Supported |
| DeepSeek | 🚧 In Progress |
| Generic JSON | ✅ Supported |

---

## 🔒 Privacy Notice

- **All data is stored locally** in your browser's LocalStorage
- No data is sent to any external server
- The app lock prevents casual access through the UI only
- Data is stored in plain text and can be accessed via browser developer tools
- For sensitive data, consider using browser profiles or encryption tools

---

## 🛠️ Tech Stack

- **Pure HTML/CSS/JavaScript** — no frameworks
- **ES Modules** for modular architecture
- **Canvas API** for charts
- **Web Crypto API** for password hashing
- **Web Speech API** for voice input
- **LocalStorage** for data persistence

---

## 📝 License

This project is open source and available for personal use.

---

## 🤝 Contributing

Contributions are welcome! Areas that need help:
- DeepSeek adapter implementation
- Additional platform adapters
- UI/UX improvements
- Bug fixes and optimizations

---

<div align="center">

**Made with ❤️ for Dreamers**

📄 **[README بالعربية](https://github.com/FatehRamya/AI_JsonViewer/blob/main/README.md)**

</div>
