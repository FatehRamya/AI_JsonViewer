# AI_JsonViewer — Your Personal AI Chat Archive

## Introduction

As AI tools like ChatGPT, Claude, Gemini, DeepSeek, and Qwen become part of our daily workflow, our conversations with these models accumulate valuable knowledge — ideas, code snippets, analyses, and important texts. The problem? These conversations are locked inside their platforms, with no easy way to organize, search, or revisit them.

**AI_JsonViewer** solves this problem. It's a web application that acts as a complete personal archive for your AI conversations, running entirely in your browser — no server, no external database, no accounts needed.

---

## The Core Idea

The app imports JSON files exported from AI platforms and transforms them into organized, browsable, editable conversations. Everything is stored locally in your browser (LocalStorage), so your data remains yours and yours alone.

### Supported Platforms

The app automatically detects JSON file formats from major platforms:

| Platform | Detection Method |
|---|---|
| **ChatGPT** | Via the `mapping` tree structure |
| **Claude** | Via the `sender` field and content structure |
| **ChatGLM** | Via `current_message_id` and `parent_id` chain |
| **Qwen** | Via sequential message structure |
| **Mistral** | Via simple `messages` array |
| **DeepSeek** | Under development |
| **Generic format** | Any `{role, content}` message array |

---

## Key Features

### 📥 Smart Import with Preview

When you import a JSON file, the app shows a preview window displaying:
- The detected platform
- Number of conversations and messages
- Titles of the first conversations

You can either confirm the import or manually change the platform if the automatic detection isn't accurate.

### 🗂️ Comprehensive Organization

- **Nested folders**: Create a tree structure to organize your conversations
- **Tags**: Add colored tags to each conversation
- **Pinning**: Pin important conversations to the top
- **Instant search**: Search through titles and content

### 💬 Conversation Viewing & Editing

- Beautiful chat bubble interface
- **Edit messages**: Manually modify any message
- **Add messages**: Insert new messages into conversations
- **Delete messages**: Remove specific messages
- **Color-code messages**: Highlight messages for easy review
- **Reactions**: Add emoji reactions to messages
- **Star ratings**: Rate conversations from 1 to 5
- **Sticky notes**: Attach notes to conversations
- **Auto-collapse**: Long messages collapse automatically with expand button

### 📤 Multi-Format Export

Export any conversation in multiple formats:
- Markdown
- Joplin
- JSON
- Plain text
- CSV (Excel)
- PDF (via print)
- Share as text or file

### 📊 Analytics & Charts

- **Activity heatmap**: GitHub-style contribution graph
- **Charts**: 30-day activity, message distribution, hourly activity
- **Statistics**: Conversation count, message count, word count
- **Timeline view**: See conversations as a chronological timeline

### 🔐 Security & Privacy

- **App lock**: Password-protect access (with clear warning that data is stored in plain text)
- **Per-conversation lock**: Lock sensitive conversations individually
- **Fully local**: Nothing ever leaves your device

### 🎨 Extensive Customization

- **Multiple themes**: Dark, Light, AMOLED, Sepia, Nord, Dracula, Solarized, Gruvbox, Tokyo Night, and a retro Pixel theme
- **Theme editor**: Create your own custom themes with a built-in editor
- **Arabic fonts**: Cairo, Amiri, Scheherazade, Noto Naskh, Noto Kufi
- **Font size & spacing**: Fine-grained control
- **Custom backgrounds**: Set your own background image
- **Custom CSS**: Add any CSS you want

### ⚡ Additional Features

- **Pomodoro timer**: Built-in productivity timer in the top bar
- **Focus mode**: Hide everything except the conversation
- **Quick Switcher**: Jump between conversations fast (Ctrl+K)
- **Undo/Redo**: Full history support
- **Trash bin**: Recover deleted conversations
- **Duplicate detection**: Find and merge duplicate conversations
- **Prompt library**: Save your favorite prompts for quick access
- **RTL/LTR support**: Full Arabic interface with English toggle
- **Keyboard shortcuts**: Ctrl+K for quick switch, Ctrl+F for search, and more

---

## Technical Stack

Built with standard web technologies:

- **Pure HTML/CSS/JavaScript** — no frameworks
- **ES Modules** for organized code structure
- **Canvas API** for charts
- **Web Crypto API** for password hashing
- **LocalStorage** for local data persistence
- **Web Speech API** for voice input
- **CSS Variables** for dynamic theming

The codebase follows a modular architecture:
```
js/
├── adapters/     # Platform-specific converters
├── features/     # Analytics, charts, pomodoro, security
├── ui/           # Modals, pickers, sidebar
├── views/        # Chat, folder, home, tasks views
└── main.js       # Application entry point
```

---

## Getting Started

1. Open `index.html` in your browser
2. Click **"📥 Import"** and select a JSON file from your AI platform
3. Review the preview and click **"✅ Import"**
4. Start organizing and browsing!

---

## Conclusion

**AI_JsonViewer** is more than just a file viewer — it's a complete personal library for your AI conversations. It combines ease of use with powerful features while respecting your privacy by keeping everything local on your device. Whether you're a developer saving useful code, a researcher storing analyses, or anyone who uses AI tools extensively — this app was built for you.
