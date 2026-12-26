# Password Generator

A React app that creates a random password. You choose the length, and whether to add numbers and symbols. You can copy the password.

## Built with
React, Vite, Tailwind CSS

## Hooks used
- **useState**: stores values that change (length, numbers, symbols, password).
- **useCallback**: keeps the same function between renders, until its dependencies change.
- **useEffect**: makes a new password when length or options change.
- **useRef**: points to the password input, so its text can be selected for copying.

## Run it
```
npm install
npm run dev
```