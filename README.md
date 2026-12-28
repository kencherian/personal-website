# KEN_OS — Personal Website & Retro Portfolio

An interactive, **Windows 98–inspired desktop OS portfolio** built with React, TypeScript, and Vite. Navigate a nostalgic desktop environment complete with draggable windows, a functional Start Menu, taskbar, custom themes, retro sound effects, and built-in mini-apps—plus a toggleable **Classic Resume View** for recruiters who want everything in one scrollable page.

![React](https://img.shields.io/badge/React-18+-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Build-646CFF?style=flat-square&logo=vite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## Features

### Desktop Environment
* **Window Management** — Open, focus, minimize, maximize, drag, and close simulated application windows (`WindowFrame`).
* **Taskbar & Start Menu** — Quick-launch apps, track active windows, and switch between the OS interface and classic view[cite: 1].
* **Custom Themes & Wallpapers** — Personalize the desktop appearance, colors, and wallpapers via `DisplayPropertiesApp` (`displayThemes.ts`)[cite: 1].
* **Screensaver & Canvas Effects** — Interactive `StarfieldCanvas` screensaver overlay[cite: 1].
* **Retro Audio Feedback** — Lightweight synthesized/web sound cues managed through `src/utils/sound.ts`[cite: 1].
* **Classic Resume View** — Dedicated `ClassicResumeView` layout for quick, linear reading alongside the full desktop experience[cite: 1].

### Built-In Applications (`src/components/apps/`)
| Application | Component | Description |
| :--- | :--- | :--- |
| **File Explorer** | `ExplorerApp.tsx` | Browse projects, folders, and portfolio assets in a retro directory tree[cite: 1]. |
| **Resume Viewer** | `ResumePdfApp.tsx` | View formatted resume details directly inside a desktop window[cite: 1]. |
| **MS-DOS Prompt** | `DosPromptApp.tsx` | Interactive command-line terminal for exploring portfolio commands[cite: 1]. |
| **Display Properties** | `DisplayPropertiesApp.tsx` | Customize system themes, colors, and screensaver settings[cite: 1]. |
| **Outlook Express** | `OutlookApp.tsx` | Retro mail client interface for contact info and messaging[cite: 1]. |
| **Notepad** | `NotepadApp.tsx` | Simple text viewer/editor styled after classic Notepad[cite: 1]. |
| **Minesweeper** | `MinesweeperApp.tsx` | Playable classic Minesweeper mini-game[cite: 1]. |
| **Shut Down Dialog** | `ShutDownDialog.tsx` | Classic system shutdown/restart prompt[cite: 1]. |

---

## Project Structure

```text
personal-website/
├── public/
│   ├── assets/aistudio/
│   ├── favicon-16x16.png
│   ├── favicon-32x32.png
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── apps/                # Built-in OS apps (Explorer, DOS, Minesweeper, etc.)
│   │   ├── classic/             # ClassicResumeView.tsx
│   │   ├── common/              # StarfieldCanvas.tsx, Win98Icons.tsx
│   │   ├── desktop/             # Desktop, DesktopIcon, Taskbar, StartMenu, ScreenSaverOverlay
│   │   └── window/              # WindowFrame.tsx
│   ├── data/
│   │   ├── displayThemes.ts     # Color schemes & display theme presets
│   │   └── portfolioData.ts     # Centralized profile, projects, and resume data
│   ├── types/
│   │   └── index.ts             # Shared TypeScript interfaces
│   ├── utils/
│   │   └── sound.ts             # Retro UI sound effects
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── .env.example
├── index.html
├── metadata.json
├── package.json
├── tsconfig.json
└── vite.config.ts
Getting Started
Prerequisites
Node.js (v18 or higher recommended)

npm (or pnpm / yarn)

Local Setup
Clone the repository

Bash
git clone [https://github.com/kencherian/personal-website.git](https://github.com/kencherian/personal-website.git)
cd personal-website
Install dependencies

Bash
npm install
Configure environment variables (if applicable)

Bash
cp .env.example .env
Start the development server

Bash
npm run dev
Open the local URL displayed in your terminal (typically http://localhost:5173).

Build for production

Bash
npm run build
npm run preview
Customization
All personal details, projects, experience, and skills are centralized in src/data/portfolioData.ts[cite: 1]. Theme palettes and desktop display options can be modified in src/data/displayThemes.ts[cite: 1].

License
This project is open source and available under the MIT License.

Author: Ken Cherian[cite: 1]
