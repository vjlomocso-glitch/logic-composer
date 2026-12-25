# Logic Composer

> Small AI experiment, released into the public domain (Unlicense). Made by one person working with AI assistants. Anyone may reuse, fork or adapt it. No guarantee of usability, correctness, stability or maintenance. Archived: not accepting changes.
> **Status: Usable**, drafting, checking, Fitch-style proofs and copying out all work in one offline page; there are no automated tests, and its layout for proofs doesn't check that a proof is valid.

One HTML file for writing logic. Type prose with formulas between dollar signs, tap symbols instead of remembering LaTeX commands, see it rendered as you go, and copy the result out as plain LaTeX or as Unicode.

**To use it, open `index.html`.** There is nothing to install, and it works offline. Your work stays in your browser; **Export all** saves it to a file.

## What it does

- **Draft:** an editor with a kit of logic symbols and a live preview. A line under the symbols explains what LaTeX does with the command or the braces at your cursor.
- **Run checks** finds slips that render without an error: braces that hide a scope (`\neg{p \land q}` prints just like `\neg p \land q`), brackets that don't pair up, arrows typed as plain characters.
- **Proof:** builds a Fitch-style proof line by line, with subproof bars and justifications, and exports it as LaTeX or plain text.
- **Notation:** a sheet of your own symbols: what each one is, how it should look and which marks it carries. The checks then compare your draft with it.

## Which one do you want?

This page came first. [Notation Composer](https://github.com/vjlomocso-glitch/notation-composer) is a later, separate tool by the same owner: split into readable files, built for phones, with macros and notation packs. Take that one to build on. Take this one if you want a single file to keep on a USB stick, or for its checks on hidden scope.

## Good to know

- Everything is in one 850 KB file, because KaTeX and its fonts are inside it.
- It was written as a page inside claude.ai. The few lines that mention `window.claude` only help with saving files there, and do nothing elsewhere.

## Licence

The page's own code and text are in the public domain under [the Unlicense](UNLICENSE). KaTeX, by Khan Academy and contributors, is inside `index.html` with its fonts and keeps its MIT licence: [KATEX-LICENSE](KATEX-LICENSE).
