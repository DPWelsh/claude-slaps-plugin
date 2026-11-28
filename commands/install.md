---
description: Buy and install Claude Slaps (Mac app, US$1.99 once) - opens the checkout, then downloads, installs and unlocks it
allowed-tools: Bash(curl -fsSL https://claudeslaps.com/install.sh:*), Bash(uname:*), Bash(sw_vers:*)
argument-hint: "[licence, if you already paid]"
---

Install Claude Slaps for the user: a Mac app (Apple Silicon, macOS 14+) that catches them on their phone while Claude works, and that they can slap to summon Claude ("Yes, master.").

1. Check this is a Mac with Apple Silicon on macOS 14 or later (`uname -m` is `arm64`, `sw_vers -productVersion` is 14 or more). If not, say so plainly and stop.
2. Tell the user, in one or two short lines: their browser is about to open the checkout (US$1.99, paid once, through Stripe); once they've paid, you'll download, install and unlock the app here. They pay in the browser themselves; never ask for or type card details.
3. Run the installer in the background, so a slow checkout doesn't time out:
   - If the user gave a licence ($ARGUMENTS is not empty): `curl -fsSL https://claudeslaps.com/install.sh | bash -s -- "$ARGUMENTS"`
   - Otherwise: `curl -fsSL https://claudeslaps.com/install.sh | bash`
   The script opens https://claudeslaps.com/buy, waits up to 15 minutes for the payment, downloads the signed app, copies it to Applications and unlocks it.
4. When it finishes, tell the user Claude Slaps is open, that a slap on the laptop then "start pomodoro" is the first thing to try, and that their licence is in the output (they should keep it). If it failed, show the error line it printed and point them to https://claudeslaps.com.
