# Install CozySkip in Safari (Mac)

Needs macOS 13 or later. This is a free, unsigned build: Apple has not checked
it, so macOS and Safari ask you to allow it. If you are not comfortable with
that, please do not install it.

1. Download `CozySkip-safari-1.0.0.zip` from https://github.com/ByteForge-sg/cozyskip/releases/latest and unzip it.
2. Move `CozySkip.app` to your Applications folder and open it. macOS will say it cannot check the app. Close that message.
3. Open System Settings > Privacy & Security, scroll down, and click Open Anyway next to CozySkip. Open the app once more.
4. In Safari > Settings > Advanced, turn on "Show features for web developers".
5. In Safari > Settings > Developer, turn on "Allow unsigned extensions". On older versions of Safari this is in the Develop menu.
6. In Safari > Settings > Extensions, turn on CozySkip and allow it on your streaming sites.
7. Reload any streaming tabs that were already open.

**Limits of an unsigned build**

- Safari turns "Allow unsigned extensions" off every time you quit it. Repeat step 5, and check step 6, after each restart.
- A Mac managed by a workplace or school may block it completely.
- It does not update by itself. To update, replace the app in Applications and open it once.
- To remove it, delete `CozySkip.app`.

These limits go away only with an Apple-signed version, which CozySkip does not have.
