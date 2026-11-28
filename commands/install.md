---
description: Buy and install Claude Slaps (Mac app, US$1.99 once) - opens the checkout, then downloads, installs and unlocks it
allowed-tools: Bash(curl -fsSL https://claudeslaps.com/install.sh:*), Bash(uname:*), Bash(sw_vers:*)
argument-hint: "[licence, if you already paid]"
---

Install Claude Slaps for the user: a Mac app (Apple Silicon, macOS 14+) that catches them on their phone while Claude works, and that they can slap to summon Claude ("Yes, master.").

1. Check this is a Mac with Apple Silicon on macOS 14 or later (`uname -m` is `arm64`, `sw_vers -productVersion` is 14 or more). If not, say so plainly and stop.
2. Tell the user, in one or two short lines, that Claude Slaps costs US$1.99, paid once, and ask for their OK before any payment. Never ask for or type card details.
3. If the user gave a licence ($ARGUMENTS is not empty), run in the background: `curl -fsSL https://claudeslaps.com/install.sh | bash -s -- "$ARGUMENTS"` and skip to step 6.
4. Otherwise run in the background: `curl -fsSL https://claudeslaps.com/install.sh | bash -s -- --agent`. It prints `CHECKOUT_URL=…` and then waits (up to 15 minutes) for the payment.
5. Pay that checkout:
   - If you have Stripe's Link Agent Wallet (link-cli) and the user has a Link account in the US or Canada: create a spend request for US$1.99 at claudeslaps.com, wait for the user to approve it, then pay the checkout page with the Link pay token.
   - Otherwise show the user CHECKOUT_URL and ask them to pay it in their browser.
6. When the installer finishes, tell the user Claude Slaps is open and unlocked, that a slap on the laptop then "start pomodoro" is the first thing to try, and that their licence is in the output (they should keep it). If it failed, show the error line it printed and point them to https://claudeslaps.com.
