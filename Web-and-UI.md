# Web and UI Development in E++

E++ is not just for algorithms—it's a high-level UI scripting language. You can build desktop windows and fetch web content without complex library imports.

---

## 🎨 Native Windows System

E++ allows you to create **Webview** windows. This means you can build modern desktop GUIs using standard HTML and CSS, which are rendered by a native system web engine.

### Creating a Basic Window
```text
create window titled "My App".
set window content of "My App" to "<h1>Hello E++!</h1>".
show windows.
```

### Advanced Window Management
You can specify the size and even load external local files into your windows:
```text
create window titled "Dashboard" sized 1024 by 768.
load file "welcome.html" into window "Dashboard".
show windows.
```

### Building a Mini Browser
E++ can act as a lightweight web browser wrapper:
```text
create window titled "Browser".
open url "https://google.com" in window "Browser".
show windows.
```

---

## 🌐 Web Fetching & Content Extraction

E++ features built-in network capabilities to fetch web pages directly.

### 1. Simple Page Fetch
```text
fetch page "https://example.com" into raw html.
say raw html.
```

### 2. Smart HTML Reading
You can automatically strip away HTML tags and extract just the readable text:
```text
fetch page "https://news.ycombinator.com" into hatter.
read text from html hatter into pure text data.
say pure text data.
```

### 3. File Interop
Read HTML files from your local disk and parse them as structured text:
```text
read html file "index.html" into storage.
say storage.
```

---

> **Important:** When using windowing features, always call `show windows.` as the final statement in your program to trigger the display.

[Return to Home](Home)
