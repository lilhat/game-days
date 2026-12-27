# Game days

One-page shared calendar for four players. Everyone taps the days they are free;
a day turns solid when all four are.

- Static page (`index.html`), hosted on GitHub Pages. No build step.
- Each player's days are one encrypted record (AES-GCM) on [textdb.dev](https://textdb.dev).
  The key and the record's address both come from the group password (PBKDF2, 600,000
  rounds) salted with the random id after `#` in the link, so you need both to read or
  change anything. Never commit either one here.
- `CHECK` in `index.html` is a hash used to spot a wrong password. Changing the password or
  the link means a new `CHECK`, and re-saving the records.
