📖 Educational Songbook App - Architecture & Design Decisions
=============================================================

🎯 Project Purpose
------------------

This is an **educational songbook application** designed to:

*   Create a beautiful digital songbook for my wife
    
*   Teach web development concepts through real-world application
    
*   Demonstrate modern web APIs and file system integration
    
*   Show how to parse and format musical chord notation
    

🏗️ Architecture Decisions
--------------------------

### 📁 Single-File Application

**Decision:** Build everything in one HTML file (index.html)

**Rationale:**

*   Easy deployment - just save one file
    
*   No build process or dependencies
    
*   Self-contained and portable
    
*   Educational - all code visible in one place
    

### 💾 File System Integration

**Decision:** Use File System Access API for local file management

**Rationale:**

*   Direct file system access from web browser
    
*   Files remain accessible outside the app (VSCode editing)
    
*   No server or database required
    
*   Modern web platform capability demonstration
    

**Trade-off:** Requires Chrome/Edge - but teaches cutting-edge web APIs

### 📂 Folder Structure Design

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   my-songbook/  ├── index.html           ← Single-file application  ├── songs/               ← Song files (.txt format)  │   ├── amazing-grace.txt  │   └── [user-songs].txt  └── templates/           ← HTML/CSS templates (future)      └── song-template.html   `

**Why this structure?**

*   Clear separation of concerns
    
*   Easy to understand and navigate
    
*   Compatible with version control
    
*   Allows manual file editing in any text editor
    

**How Structure is Created:**

1.  User saves index.html to any folder
    
2.  User opens app and clicks "Load Songbook Folder"
    
3.  App automatically creates songs/ and templates/ folders
    
4.  App generates example song and default template
    

🎼 Song Format Design
---------------------

### 📝 YAML Front Matter + Chord Notation

**Decision:** Use YAML metadata + simple chord bracket notation

yaml

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   ---  title: Amazing Grace  artist: John Newton  key: G  tempo: Slow  tags: [hymn, classic, worship]  ---  [Verse 1]  [G]Amazing [C]Grace, how [G]sweet the sound  That saved a [D]wretch like [G]me   `

**Rationale:**

*   Human-readable format
    
*   Industry standard (Jekyll, Hugo, etc.)
    
*   Easy to parse programmatically
    
*   Chord notation matches musician expectations
    
*   Extensible for future metadata
    

### 🎨 Chord Display Algorithm

**Challenge:** Position chords above correct syllables

**Solution:** Parse \[chord\]lyric patterns and create aligned HTML

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   Input:  [G]Amazing [C]Grace, how [G]sweet the sound  Output: G    C         G          Amazing Grace, how sweet the sound   `

**Implementation:** Regular expressions + DOM generation

🎓 Educational Design
---------------------

### 📚 Learning Integration

*   **Extensive Comments:** Every function and concept explained
    
*   **Interactive Tooltips:** Hover explanations of UI elements
    
*   **Progressive Complexity:** Simple concepts first, advanced later
    
*   **Real-World Application:** Learning through building something meaningful
    

### 💡 Concepts Taught

*   HTML structure and semantics
    
*   CSS styling and layout (Grid, Flexbox)
    
*   JavaScript DOM manipulation
    
*   Event handling and user interaction
    
*   Asynchronous programming (async/await)
    
*   File system integration
    
*   String processing and regular expressions
    
*   Array methods and data structures
    

⚙️ Technical Specifications
---------------------------

### 🌐 Browser Requirements

*   **Required:** Chrome 86+ or Edge 86+ (Chromium-based)
    
*   **Why:** File System Access API support
    
*   **Fallback:** Error message for unsupported browsers
    

### 🔧 No Dependencies

**Decision:** Zero external dependencies

**Benefits:**

*   No package management
    
*   No build process
    
*   Completely self-contained
    
*   Educational code is all visible
    

🚀 Development Workflow
-----------------------

### 💻 Dual Interface Design

**This app is designed to be fully operational both in the browser UI and through direct file editing in VSCode.** Users can choose their preferred workflow or mix both approaches.

#### 🌐 Browser UI Workflow
1. Open `index.html` in Chrome/Edge
2. Click "📂 Load Songbook Folder" to select your project folder
3. App creates folder structure automatically
4. Use UI buttons to create, edit, save, and delete songs
5. Live preview shows formatted songs with chords

#### 📝 VSCode Direct Editing Workflow
1. Open your songbook folder in VSCode
2. Edit `.txt` files in `songs/` directory directly
3. Use YAML frontmatter for metadata
4. Write chord notation with `[G]` bracket format
5. Refresh browser to see changes

### 🔄 File-First Architecture

**Everything is stored as plain text files:**
- **Songs:** `.txt` files with YAML frontmatter + content
- **Templates:** `.txt` files with CSS + HTML structure  
- **No Database:** Files are the source of truth
- **Version Control Ready:** All plain text, perfect for Git

### 📁 Folder Structure Created by App

```
my-songbook/
├── index.html              ← Single-file web application
├── songs/                  ← Your song collection
│   ├── amazing-grace.txt   ← Individual song files
│   ├── house-of-gold.txt
│   └── [your-songs].txt
└── templates/              ← Display customization
    └── song-template.txt   ← CSS + HTML template
```

### 🔧 VSCode Editing Tips

**Song File Format:**
```yaml
---
title: Amazing Grace
artist: John Newton  
key: G
tempo: Slow
tags: [hymn, classic, worship]
---

[Verse 1]
[G]Amazing [C]Grace, how [G]sweet the sound
That saved a [D]wretch like [G]me
```

**Template Customization:**
- Edit `templates/song-template.txt` to change how songs look
- Modify CSS classes and HTML structure
- Use `{{title}}`, `{{artist}}`, `{{content}}` variables

### 🔄 Development Process

1. **Save** index.html to your project folder
2. **Open** in Chrome/Edge (File System Access API required)  
3. **Load** folder to create structure or use existing one
4. **Edit** songs in UI or VSCode - your choice!
5. **Template** customization through either interface
6. **Version Control** - everything is plain text and Git-ready

### 💾 Persistence Features

- **Folder Memory:** App remembers your last songbook folder
- **Auto-Save:** Changes save immediately to files
- **Sync:** VSCode edits appear after browser refresh
- **No Lock-in:** All data in standard text files
    

🎵 Song Processing Pipeline
---------------------------

### 1\. File Reading

javascript

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   // File System Access API reads .txt files  const file = await handle.getFile();  const content = await file.text();   `

### 2\. YAML Parsing

javascript

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   // Simple YAML parser extracts metadata  const metadata = parseYAML(frontMatterContent);   `

### 3\. Chord Notation Processing

javascript

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   // Regex finds [chord] patterns and positions them  const chordRegex = /\[([^\]]+)\]/g;   `

### 4\. HTML Generation

javascript

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   // Creates aligned chord/lyric pairs        G        Amazing     `

🔮 Future Enhancements
----------------------

*   Template system for custom song layouts
    
*   Chord transposition functionality
    
*   Print-friendly CSS layouts
    
*   Song import from various formats (ChordPro, etc.)
    
*   Chord diagram generation
    
*   Export to PDF functionality
    
*   Search and filtering improvements
    
*   Song playlist/setlist creation
    

🧠 Learning Outcomes
--------------------

After working with this project, developers will understand:

*   Modern web file system integration
    
*   Text parsing and regular expressions
    
*   DOM manipulation and dynamic content generation
    
*   CSS layout techniques (Grid, Flexbox)
    
*   Asynchronous JavaScript programming
    
*   Event-driven architecture
    
*   User interface design principles
    
*   Project structure and organization
    

📚 Code Learning Features
-------------------------

### Comment Strategy

*   **Function Headers:** Explain purpose and approach
    
*   **Learning Notes:** Educational callouts for new concepts
    
*   **Inline Comments:** Clarify complex logic
    

### Tooltip System

html

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML

### Progressive Complexity

*   Start with simple DOM manipulation
    
*   Progress to file system APIs
    
*   Advanced string processing
    
*   Complete application architecture
    

_This project demonstrates that learning web development doesn't require complex frameworks or build tools - just modern web APIs, thoughtful architecture, and a meaningful goal._