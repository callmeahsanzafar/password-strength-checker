# Password Strength Checker — پاس ورڈ کی مضبوطی جانچیں

A defensive, educational web demo that shows — in Urdu and English — how
strong a password is and how to make it better, without the password ever
leaving the user's device.

## Problem

Weak, reused passwords (`123456`, names, birth years, `qwerty`) are one of
the easiest ways accounts get taken over. Most strength meters are
English-only, unexplained, and users rightly worry about typing a real
password into a website.

## Features

- Password input with show/hide toggle; feedback updates as you type.
- Score meter (0–100) with a plain-language verdict.
- Entropy estimate in bits, with penalties for predictable patterns.
- Crack-time estimate under a clearly stated assumption: an offline
  fast-hash attack at 10 billion (10¹⁰) guesses per second on powerful
  hardware, averaging half the search space.
- Pattern checks, each explained in Urdu (RTL) and English:
  - length (12+ recommended),
  - character-class variety (lowercase / uppercase / digits / symbols),
  - membership in a built-in common-password list (~200 entries, including
    common Pakistani names, cities, and local-service words),
  - common-word bases (e.g. a name plus digits),
  - sequences (`abc`, `123`, `321`),
  - repeated characters/patterns (`aaa`, `abcabc`),
  - keyboard walks (`qwerty`, `asdf`),
  - years/dates (birth years are guessed early).
- Practical tips: unique passwords per account, passphrases, 2FA, password
  managers, never sharing OTP/PIN.
- **100% local:** everything runs in the page; nothing is sent anywhere,
  nothing is stored, no internet connection is used. The page also advises
  users to test a sample/new password rather than a real important one.

## How to Run

No installation, no server, no internet needed.

1. Download or clone this folder.
2. Open `index.html` in any modern browser (double-click it — it works from
   `file://`).
3. Type a password and watch the score, entropy, crack-time estimate, and
   per-check explanations update live.

## Tech

- Single self-contained `index.html` — inline CSS and vanilla JavaScript.
- No frameworks, no CDN, no external requests, no build step.
- Entropy model: `length × log2(character pool)` minus pattern penalties,
  implemented as a pure `analyzePassword()` function.

## Honest Limits

- This is an **educational demo**, not a security audit.
- Entropy and crack time are simple-formula estimates. Real safety also
  depends on how a website stores passwords (slow hashing, salting), rate
  limiting, 2FA, and whether the password was reused or leaked elsewhere.
- The common-password list is only ~200 entries for demonstration; real
  breach lists contain millions. "Not in the list" does **not** prove a
  password is safe.
- No accuracy or guarantee is claimed; a high score means "hard to guess by
  brute force under the stated assumption", nothing more.

## Future Scope

- Larger common-password and dictionary-word lists (still fully local).
- Passphrase generator (random word combinations) with Urdu word list.
- zxcvbn-style pattern matching for dates, names, and l33t substitutions.
- Guidance screens for enabling 2FA on common services.
- Printable one-page Urdu handout for community/school awareness sessions.

## Screenshots

> Placeholder: add screenshots here.
>
> - `screenshots/home-urdu.png` — Urdu interface
> - `screenshots/weak-password.png` — weak password with explanations
> - `screenshots/strong-password.png` — strong password result
