# Keyboard Shortcut Accessibility Support

**Developer:** Davies

A keyboard shortcuts button was added to the HEAT user interface to improve accessibility for users with blindness, low vision, or tunnel vision. The button displayed the available keyboard shortcuts so that users could navigate the program more easily without relying on a mouse.

The implementation was placed in `WindowManager.java`, as this class contained the existing window controls and buttons. Small test changes were made first to understand how the large codebase responded before the shortcut button was added.

Although the feature was successfully implemented and documented on the Git Wiki, it was later removed from the final design following customer feedback. The feedback suggested that all accessibility options should be kept together in one area, rather than having the shortcut button placed separately.

## Feature Purpose

The purpose of the shortcut button was to make HEAT easier to use for users who depend on keyboard navigation. Instead of searching through menus or using a mouse, users could open a shortcut guide and quickly see the commands available in the program.

## Example Shortcuts Included

Examples of shortcuts included in the guide were:

- `Ctrl + N` - New file
- `Ctrl + O` - Open file
- `Ctrl + S` - Save file
- `Ctrl + Q` - Quit HEAT
- `Ctrl + H` - Help
- `Ctrl + G` - Switch between editor and console
- `Ctrl + L` - Load and compile the current Haskell file
- `Ctrl + I` - Interrupt or stop a running evaluation
- `Ctrl + T` - Run tests
- `Enter` - Run expression typed in the console

## Implementation Summary

The prototype used Java Swing. A `JButton` was created with the label `Shortcuts`, and an `ActionListener` was added so that clicking the button called the `showKeyboardShortcuts()` method.

The shortcut information was displayed using `JOptionPane.showMessageDialog()`, which opened a clear pop-up window listing the keyboard shortcuts.

## Design Change

The shortcut button was removed from the final design because customer feedback suggested that accessibility options should be grouped together. This meant the shortcut information was better suited to the main Accessibility area rather than being placed as a separate toolbar button.

## What I Learned

This feature helped me practise reading and modifying a large Java codebase, working with Java Swing components, and understanding how accessibility requirements can affect design decisions. It also showed that a feature can still be useful during development even if the final design changes after feedback.
