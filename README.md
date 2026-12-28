# OneDrive links

An extension of Office: links to OneDrive files show their title, state and person. One file, `extension.json`: no code, no service. Office keeps the sign-ins and makes the calls.

It takes over what Office read by itself: the sign-ins people gave, the lists on pages and the links go on.

| File | Holds |
| --- | --- |
| `extension.json` | Which links are OneDrive's, what Office asks OneDrive, and where each word is in the answer |
| `test/answers/` | Answers in the form of [OneDrive's API](https://learn.microsoft.com/graph/api/shares-get) |
| `test/links.test.mjs` | The links people paste, and what those answers give |

To use it, read [docs/use-it.md](docs/use-it.md).

## Work on it

1. Run `make install`, then `make test`. `make` alone lists every command.
   Check: the tests pass, and it ends with `0 problems`.
2. Run `make dev OFFICE=<address>`, with the address of a test organization where you signed in to OneDrive, and select **Allow** in the browser.
   Check: a link to a file shows its name. Ctrl+C removes it, and Office reads the links by itself again.

> Note: it needs `office-ext` 0.2.1 or later, for `takesOver`.

> Note: to give the address once for all: `git config office.address <address>`. Without `make`, as on Windows, `package.json` has the same commands: `npm run dev`.

## Release a version

1. Raise `version` in `extension.json` and `package.json`.
2. Push. Check: **test** is green under **Actions**.
3. Run `make submit OFFICE=<address of your Office>`, and paste the provider's key, or have it in `OFFICE_PROVIDER_KEY`.
   Check: it prints `Submitted:`, and the address where you follow it.

## License

AGPLv3: see [LICENSE](LICENSE). Copyright (C) 2026 CTO UP.
