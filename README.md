# StatuslyGit

**See your Git status at a glance, right in Finder on your Mac.**
Inspired by that lovely tortoise, though we wouldn't dare compare. Free for everyone!

StatuslyGit puts little badges on your files and folders in Finder (changed, new, deleted, all good) and adds a right-click menu for the everyday Git jobs: commit, history, branches, undo. No typing in Terminal needed.

## Download
Grab the latest `.dmg` from the [Releases page](../../releases/latest), open it, and drag StatuslyGit to Applications.

**You need:** macOS 14 (Sonoma) or newer, and Git installed on your Mac (macOS offers to install it the first time you need it).

## First launch
1. Open StatuslyGit and agree to the licence.
2. Follow the short setup to switch on the Finder extension (System Settings > Login Items & Extensions > Finder).
3. Add a project folder from the menu-bar icon, or pick "Create Git project…".

## Good to know
- **Free, closed source.** The app is signed and notarized by Apple's process, so macOS opens it without scary warnings.
- **Private.** It collects nothing and sends nothing about you. The only thing it does online is a once-a-day check for a newer version, which you can switch off in Settings. See [PRIVACY.md](PRIVACY.md).
- **Licence:** see [EULA.md](EULA.md).
- **Safety first.** The design went through a security and risk review before any code was written (Git is only run on projects you add and trust, and risky actions have safety nets). A full review of the finished code is planned right after this first release; fixes arrive as updates.
- Always keep backups of important work. Revert and undo have safety nets, but nothing replaces a backup.

## Feedback
Found a bug or have an idea? Open an [issue](../../issues) or email auz_api@auzduckeyltd.com. If something is not working, the menu-bar item "Copy debug log" gives you text to paste into your message.
