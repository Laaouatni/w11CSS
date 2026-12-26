# Windows 11 CSS
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/w11CSS)

**A browser-based Windows 11-inspired desktop UI built with HTML, CSS, and vanilla JavaScript.**

## Why I am keeping the code as it is

Thank you for all the stars ⭐. I know this is not the cleanest or most modern code, but I am intentionally keeping the original implementation instead of refactoring it. When I built it, I was a junior developer too, and I want other beginners to be able to explore a straightforward project made with plain HTML, CSS, and JavaScript.

The project has received a lot of stars, which tells me that the original version is useful to people as it is. This repository is a snapshot of how I learned and built the interface; it is not meant to demonstrate current best practices. You are welcome to fork it and make your own improvements.

## Live demo

[w11-clone.vercel.app](https://w11-clone.vercel.app)

## What this project is



https://github.com/user-attachments/assets/8daa24aa-d6be-4b06-beac-58fff38fe714



This is a visual, interactive desktop-style recreation inspired by Windows 11. It runs in a web browser and uses local HTML, CSS, JavaScript, and image/video assets. It is not Windows, an operating system, or a full desktop environment; the interface imitates selected desktop interactions.

The repository is deliberately small: `index.html` contains the interface, `style.css` provides the visual design and animations, and `script.js` wires up the interactions. No framework, package manager, or build step is required.

## Features

- A bottom taskbar with a Start button, search and widget controls, decorative system icons, and a live clock/date.
- An animated Start menu with a grid of app icons and a recommended-items area.
- A widget panel, notification panel, and search panel styled as desktop UI. Several of their contents are placeholders.
- Clicking an app icon opens a generic mock window displaying that app's name and icon.
- The mock window can be dragged by its title bar, resized using the browser's native CSS resize behavior, maximized, minimized, and closed.
- Dragging the window to the left, right, or top edge triggers a simple snap-like layout.
- A desktop selection rectangle follows the mouse while dragging on the desktop.
- A visual power-off animation; it does not shut down the device or operating system.
- A minimum viewport check that displays a notice on screens narrower than 800 px or shorter than 600 px.

The app search, widget content, notifications, and applications are mockups rather than real Windows services. The weather card is static and its link opens Weather.com.

## Run locally

There are no dependencies to install. Clone the repository and either open `index.html` in a desktop browser or serve the project directory locally:

```bash
git clone https://github.com/Laaouatni/w11CSS.git
cd w11CSS
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000). A desktop-sized viewport is recommended; the page intentionally shows an unsupported-device notice below its minimum width or height.

## Project files

| File or directory | Purpose |
| --- | --- |
| `index.html` | Desktop UI markup, menus, panels, window controls, and local media references. |
| `style.css` | Layout, visual styling, transitions, animations, and viewport-specific rules. |
| `script.js` | Click handlers, panel switching, clock/date updates, window movement and snapping, minimize/maximize/close behavior, and drag selection. |
| `images/` | Desktop background images, icons, and the short background video. |
| `LICENSE` | MIT license. |

## Screenshots and interaction demos

### User interface

![Windows 11-inspired desktop interface](https://user-images.githubusercontent.com/87947051/145460305-997d42b9-3b7d-49e9-8da3-1d4e15563b66.png)

## Table of contents

- [Why I am keeping the code as it is](#why-i-am-keeping-the-code-as-it-is)
- [Live demo](#live-demo)
- [What this project is](#what-this-project-is)
- [Features](#features)
- [Run locally](#run-locally)
- [Project files](#project-files)
- [Screenshots and interaction demos](#screenshots-and-interaction-demos)
  - [User interface](#user-interface)
  - [Desktop drag-selection](#desktop-drag-selection)
  - [Start menu](#start-menu)
  - [Widgets panel](#widgets-panel)
  - [Opening an app window](#opening-an-app-window)
  - [Moving and resizing a window](#moving-and-resizing-a-window)
  - [Snap-style layouts](#snap-style-layouts)
  - [Minimized window in the taskbar](#minimized-window-in-the-taskbar)
- [Development history](#development-history)
- [Known limitations](#known-limitations)
- [License](#license)

### Desktop drag-selection
![selection drag windows 11 clone](https://user-images.githubusercontent.com/87947051/147878194-a7d1806e-caed-4633-875d-273df00374d9.gif)

### Start menu

The Start button opens a panel with app icons and a recommended-items area. Selecting an app icon updates the title and icon in the generic mock window shown below.

#### Static screenshot

![windows 11 start section clone](https://user-images.githubusercontent.com/87947051/145460298-84d0d60b-c15e-4639-9525-a0e2dd5ddf51.png)

#### Animated GIF

![windows 11 start menu animation](https://user-images.githubusercontent.com/87947051/147880209-195156a0-69bb-4538-a2f7-e10e59fc889e.gif)

-----

### Widgets panel

The widget control opens a panel with weather, calendar, gallery, video, and to-do cards. Most cards are visual placeholders; the weather card contains a static value and a link to Weather.com.

#### Static screenshot

![windows 11 widget section clone](https://user-images.githubusercontent.com/87947051/145460294-80e07f69-d55b-4ee9-8de9-ca66641beefe.png)

#### Animated GIF

![Widget windows 11 animation](https://user-images.githubusercontent.com/87947051/147880802-da349f95-08bb-4814-b746-d54262802287.gif)

-----

### Opening an app window

Clicking one of the Start-menu app icons opens the shared mock window and displays the selected app's label and icon. It does not launch the corresponding desktop application.

#### Static screenshot

![windows tab windows 11 clone](https://user-images.githubusercontent.com/87947051/145460289-6d894b1b-84ca-4e64-81a1-3126798ca601.png)

#### Animated GIF

![windows tab window generated, windows 11 dark animation](https://user-images.githubusercontent.com/87947051/147881150-93a6c02e-0eec-4ba6-a96f-bd3240a269ce.gif)

-----

### Moving and resizing a window

Drag the title bar to move the mock window. The window uses the browser's native CSS `resize` behavior for resizing.

#### Static screenshot

![windows 11 tab movement and rezible clone](https://user-images.githubusercontent.com/87947051/145460285-5bf51d47-5bd0-4576-83b0-ff434527104e.png)

#### Animated demonstrations

##### Moving the window with the mouse

![movable window in windows 11 clone html css javascript animation](https://user-images.githubusercontent.com/87947051/147881528-a46aa162-f011-4d6b-b291-606ee7b52274.gif)

##### Resizing the window with CSS

![resize window in windows 11 clone animation](https://user-images.githubusercontent.com/87947051/147881807-422861ed-1cd0-441b-83f5-ca8d0ac9ccc6.gif)

-----

### Snap-style layouts

Dragging the window against the left, right, or top edge applies a simple half-screen or full-screen layout.

#### Left snap

##### Static screenshot

![windows 11 clone tab, can fit all right or left space](https://user-images.githubusercontent.com/87947051/145460277-a0fcf6a4-1b42-4745-8a30-11f3f7ad5547.png)

##### Animated GIF

![left snap animation windows 11](https://user-images.githubusercontent.com/87947051/147882279-8209b89f-b08b-4bfd-8367-0e2b222e45c3.gif)

#### Right snap

##### Static screenshot

![Immagine 2021-12-11 123206](https://user-images.githubusercontent.com/87947051/145674918-8fd6a583-0f7f-4fd3-baee-0ffebfbfef81.png)

#### Full-screen snap

##### Static screenshot
![all height tab windows 11 clone](https://user-images.githubusercontent.com/87947051/145670904-df8eb745-e670-4a82-b04d-1980ec501bbc.png)

##### Animated GIF
![full screen window tab in windows 11](https://user-images.githubusercontent.com/87947051/147883682-420d7882-03d9-4ded-9054-1949a78113d5.gif)

-----

### Minimized window in the taskbar

Minimizing the mock window hides it and adds an icon to the taskbar. The taskbar uses flexbox to center its icons.

#### Static screenshot
![navbar windows 11 html css clone](https://user-images.githubusercontent.com/87947051/145670732-259b9747-22e0-45e9-9c8e-b534341875fd.png)

#### Animated GIF
![gif navbar minimized icons](https://user-images.githubusercontent.com/87947051/147884263-2fc03350-ea53-487e-87b1-4c203ad335ad.gif)


-----

## Development history

The repository contains 161 commits. Most of the implementation was developed in short iterations between late November and December 2021, followed by refinements and documentation updates:

| Period | Development focus |
| --- | --- |
| **November 27–30, 2021** | Initial desktop layout and beta iterations; fixing early JavaScript interactions and introducing the minimum-screen-size notice. |
| **December 1–5, 2021** | Building out the Start menu, taskbar, mock app window, widgets, and window controls. |
| **December 6–11, 2021** | Refining drag-selection, clock/date display, snapping, responsive behavior, and interface details. The README also grew to include screenshots and animated demonstrations of the features. |
| **January–February 2022** | Further interaction and layout fixes, README/table-of-contents cleanup, and a fix for the image counter. |
| **2023–2024** | README maintenance and a small CSS update merged from a contributor in December 2024. |

The README's screenshots and GIFs are part of that record: they show how the interface looked and behaved during the project's development, and are intentionally retained here.

## Known limitations

- This is a front-end visual recreation, not a Windows emulator or operating system.
- Search, notifications, and most widget cards are placeholders; the app icons only populate a generic mock window.
- Taskbar Wi-Fi, sound, and battery icons are decorative. The clock and date are generated in the browser.
- The window movement and desktop drag-selection are based on mouse events, and the page intentionally reports smaller screens as unsupported.
- There is no backend, persistence, real application launching, or operating-system integration.
- The code is intentionally kept in its original, beginner-readable form rather than modernized. Fork the repository if you want to experiment with a refactor.

This is an unofficial fan-made project inspired by Windows 11 and is not affiliated with or endorsed by Microsoft.

## License

This project is released under the [MIT License](LICENSE).

![w11 views](https://visitor-badge.glitch.me/badge?page_id=w11CSS)

The visitor counter started on February 3, 2022, after the project had already been published in late 2021.
