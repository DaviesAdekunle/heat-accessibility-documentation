# HEAT Accessibility Keyboard Support

## Overview

This project documents my software engineering contribution to the HEAT accessibility group project. HEAT is a Java-based educational IDE used for teaching Haskell.

My work focused on keyboard accessibility and making shortcut information easier for visually impaired users to access.

## Academic Context

This project was completed as part of my MSc Computer Science (Artificial Intelligence) studies at the University of Kent.

## Aim

The aim of this project was to improve accessibility in HEAT by supporting users who rely on keyboard navigation rather than mouse navigation. This included users with visual impairments such as low vision, blindness, or tunnel vision.

## My Contribution

My contribution focused on keyboard shortcut accessibility.

During development, I created a shortcut button prototype that displayed available keyboard shortcuts. The purpose was to help users quickly find useful commands and navigate the program more easily without relying only on a mouse.

The implementation was placed in `WindowManager.java`, as this class contained existing window controls and buttons. I made small test changes first to understand how the large codebase responded before adding the shortcut button.

The standalone shortcut button was later removed during the final design process because customer feedback suggested that all accessibility options should be kept together in one area. This was a design decision made to keep accessibility features in a clearer and more organised location.

## Screenshots

### Shortcut Dialog Code

This screenshot shows the Java method used to build and display the keyboard shortcut information dialog.

![Shortcut dialog code](screenshots/keyboard_shortcuts_method.png)

### Shortcut Button Code

This screenshot shows the Java Swing code used to create the prototype `Shortcuts` button and connect it to the shortcut dialog.

![Shortcut button code](screenshots/shortcut_button_code.png)

### Shortcut Button Prototype in HEAT

This screenshot shows the prototype `Shortcuts` button added to the HEAT interface during development.

![Shortcut button in HEAT](screenshots/shortcut_button_in_ui.png)

### Keyboard Shortcuts Dialog

This screenshot shows the shortcut guide opened from the prototype button.

![Keyboard shortcuts dialog](screenshots/keyboard_shortcuts_dialog.png)

## Final Design Outcome

Although the separate shortcut button was not kept in the final design, the feature was successfully implemented and documented during development. The final design moved accessibility-related options into one area based on customer feedback.

## Example Shortcuts

Examples of shortcuts included in the prototype:

- `Ctrl + N` - New file
- `Ctrl + O` - Open file
- `Ctrl + S` - Save file
- `Ctrl + Q` - Quit HEAT
- `Ctrl + D` - Options
- `Ctrl + H` - Help
- `Ctrl + G` - Switch between editor and console
- `Ctrl + L` - Load and compile the current Haskell file
- `Ctrl + I` - Interrupt or stop a running evaluation
- `Ctrl + T` - Run tests
- `Enter` - Run expression typed in the console
- `Up Arrow` - Previous console command
- `Down Arrow` - Next console command

## Project Structure

```text
heat-accessibility-documentation/
│
├── README.md
├── .gitignore
│
├── screenshots/
│   ├── keyboard_shortcuts_method.png
│   ├── shortcut_button_code.png
│   ├── shortcut_button_in_ui.png
│   └── keyboard_shortcuts_dialog.png
│
└── docs/
    └── gitwiki_writeup.md
```

## Tools and Technologies

- Java
- Java Swing
- Eclipse
- GitLab
- GitWiki documentation
- Software testing
- Code inspection

## Software Engineering Skills Demonstrated

- Working with an existing Java codebase
- Understanding Java Swing GUI code
- Designing an accessibility-focused feature
- Using GitLab during a group project
- Documenting changes through GitWiki
- Responding to customer feedback and design changes
- Explaining technical work clearly

## What I Learned

This project helped me understand how accessibility features are planned, implemented, reviewed, and sometimes redesigned. I learned that a feature can still contribute to the development process even if the first prototype is changed or removed during the final design.

## AI Use Disclosure

AI tools were used for debugging and understanding codebase . All final code, outputs, analysis, and project decisions were reviewed and understood by me.

## Notes

The full group codebase is not included in this repository. This repository focuses on my individual contribution, screenshots, and documentation.
