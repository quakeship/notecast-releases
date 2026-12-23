# Notecast

A small notepad that floats over your other windows. Press `⌥⌘N` in any app, write the thought down, and press it again to put it away. Turn on sync and the same notes are on your other devices and in the browser.

## Download for Mac

**[Download the latest version](https://github.com/quakeship/notecast-releases/releases/latest)** (free, about 2 MB). It needs macOS 14 or later on an Apple Silicon Mac (M1 or newer).

1. Open `Notecast-v*-arm64.dmg` and drag **Notecast** into **Applications**.
2. Notecast isn't notarized by Apple yet, so macOS may block it the first time. If it does, run this once in Terminal, then open it again:

```bash
xattr -dr com.apple.quarantine /Applications/Notecast.app
```

Updating? Quit Notecast and replace the app in Applications. Your notes stay where they are.

## The same notes everywhere

- **Google Drive sync:** sign in with Google in Settings and your notes stay the same on all your devices. It's optional, and off until you sign in.
- **In any browser:** read and edit your notes at [quakeship.com/notecast](https://quakeship.com/notecast/).
- **Changed a note on two devices?** Both versions are kept.
- **Private:** your notes go straight to a private folder in your own Drive, never through our servers. There is no Notecast account, no ads and no tracking. See the [privacy policy](https://quakeship.com/apps/notecast-privacy).

Android and Windows versions are on their way.

## Features

- **Three window modes** for when you click away:
  - **Floating:** stays on top, as it is
  - **Ghost:** fades to an outline you can click through
  - **Tucked away:** shrinks to an icon at the edge of the screen
- **Formats as you type:** headings, bold, italic, code, quotes, lists and checklists you can tick, all plain Markdown underneath
- **Search everything:** `⌘P` finds any note or command
- **Picks up where you left off:** each note reopens at the place you last scrolled to
- **Make it yours:** 12 backgrounds, 12 glow colors, any font on your Mac, and pinch to change the text size
- **Light:** a native Mac app with no helper processes, and no special permissions needed
- **Your files:** every note is a plain Markdown file in `~/Library/Application Support/Notecast/notes/`

## Keyboard shortcuts

### Getting around

| Shortcut | Action |
| :--- | :--- |
| `⌥⌘N` (configurable) | Show / hide Notecast |
| `⌘P` | Search notes & run commands |
| `⌘⇧P` | Search notes only |
| `⌘N` | Create a new note |
| `⌘L` | Show / hide notes list |
| `Esc` | Dismiss palette or notes list |
| `⌘,` | Open Settings |

### Writing

| Shortcut | Action |
| :--- | :--- |
| `⌘B` | Bold (`**text**`) |
| `⌘I` | Italic (`*text*`) |
| `⌘E` | Inline code (`` `code` ``) |
| `⌘⇧X` | Strikethrough (`~~text~~`) |
| `⌘↩` or `⌘⇧L` | Toggle checklist (`- [ ]` ↔ `- [x]`) |
| `Tab` / `⇧Tab` | Indent / outdent list items or selection |
| `⌘+` / `⌘-` / `⌘0`, or pinch | Increase / decrease / reset font size |

## Help

Questions or problems: [support@quakeship.com](mailto:support@quakeship.com)

This repository holds downloads only. The source is private.
