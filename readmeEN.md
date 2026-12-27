# AI_JsonViewer

**Your Personal AI Chat Archive — runs entirely in your browser.**

AI_JsonViewer is a web application that imports, organizes, and archives your AI conversations from platforms like ChatGPT, Claude, Gemini, and more. No server, no accounts, no data leaves your device.

---

## ✨ Features

### 📥 Smart Import
- Automatic platform detection (ChatGPT, Claude, ChatGLM, Qwen, Mistral, generic formats)
- Import preview with conversation count and titles
- Manual platform override option
- Multi-file import support

### 🗂️ Organization
- Nested folder structure
- Colored tags for conversations
- Pin important conversations
- Full-text search across all content

### 💬 Conversation Tools
- Beautiful chat bubble interface
- Edit, add, or delete messages
- Color-code individual messages
- Emoji reactions
- Star ratings (1–5)
- Sticky notes per conversation
- Auto-collapse long messages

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

**Made with ❤️ for Dreamers**
