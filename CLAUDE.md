# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an **educational songbook web application** built as a single-file HTML project. It's designed as a learning tool that demonstrates modern web development concepts through a practical application - creating a digital songbook for managing songs with chord notation.

## Architecture

### Single-File Application Structure
- **Main Application**: `index.html` - Contains all HTML, CSS, and JavaScript in one self-contained file
- **No Build Process**: No dependencies, package managers, or build tools required
- **File Structure**: Application creates and manages:
  - `songs/` - Song files in `.txt` format with YAML frontmatter + chord notation
  - `templates/` - HTML/CSS templates for song formatting (future feature)

### Key Technical Components

**File System Integration**:
- Uses File System Access API for local file management
- Requires Chrome 86+ or Edge 86+ (Chromium-based browsers only)
- Creates folder structure automatically when user loads a directory

**Song Format**:
- YAML frontmatter for metadata (title, artist, key, tempo, tags)
- Chord notation using bracket format: `[G]Amazing [C]Grace`
- Section labels: `[Verse 1]`, `[Chorus]`, `[Bridge]`

**Core Processing Pipeline**:
1. **File Reading**: File System Access API reads `.txt` files
2. **YAML Parsing**: Custom parser extracts metadata from frontmatter
3. **Chord Processing**: Regex-based parser handles `[chord]` notation
4. **HTML Generation**: Creates aligned chord/lyric display

## Development Commands

Since this is a single-file application with no build process:

**To Run**:
1. Save `index.html` to any folder
2. Open in Chrome/Edge browser
3. Click "Load Songbook Folder" to initialize project structure

**No Build/Test Commands**: This project intentionally has no build process, dependencies, or test framework to demonstrate pure web development.

## Code Architecture

### Main JavaScript Functions

**File Management**:
- `loadSongbookFolder()` - Initializes File System Access API
- `createDefaultStructure()` - Creates songs/ and templates/ folders
- `loadAllSongs()` - Reads all .txt files from songs/ directory
- `saveCurrentSong()` - Writes song content to file system

**Song Processing**:
- `parseSong()` - Handles YAML frontmatter + content parsing
- `formatSongContent()` - Converts text to HTML with chord alignment
- `formatChordLine()` - Complex regex processing for chord positioning
- `updatePreview()` - Real-time preview generation as user types

**UI Management**:
- Three-panel layout: Sidebar (file list) + Editor + Live Preview
- Event-driven architecture using onclick handlers and oninput events
- Tooltip system for educational explanations

### CSS Layout System
- CSS Grid for main layout (`grid-template-columns: 300px 1fr 1fr`)
- Flexbox for chord/lyric alignment within songs
- Responsive design with mobile breakpoints
- Custom chord positioning using absolute positioning

## Educational Features

The codebase includes extensive educational comments and features:
- **Learning Notes**: Comments explaining concepts like async/await, DOM manipulation, regex
- **Tooltip System**: Hover explanations using `data-tooltip` attributes
- **Progressive Complexity**: Code organized from simple to advanced concepts
- **Real-World Application**: Demonstrates practical file system integration

## Browser Requirements

**Required**: Chrome 86+ or Edge 86+ (Chromium-based browsers)
**Reason**: File System Access API support
**Fallback**: Application shows error message for unsupported browsers

## File Editing Workflow

Songs can be edited in two ways:
1. **UI Editor**: In-app textarea with live preview
2. **External Editor**: Direct editing of .txt files in VS Code or any text editor

This dual approach serves both technical and non-technical users while maintaining version control compatibility.