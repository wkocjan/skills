# skills

[![skills.sh](https://skills.sh/b/wkocjan/skills)](https://skills.sh/wkocjan/skills)

Agent skills I use with Claude Code and Codex.

## persona-lens

https://github.com/user-attachments/assets/0ab7c8d2-e8ac-4ada-893b-894dc8baf4cd

Checks your app the way real people meet it: a stranger on their phone, someone with an empty account, someone with years of data. Reports where they don't understand a screen, a term or what a button will do, and where they get stuck.

- On the first run it sets up personas and scenarios for your project and saves them in `.agents/user-personas.md`.
- Checks mobile and desktop in a fresh browser, opening every button and link one step deep.
- Writes an HTML report a product manager can read: who it works for, where it doesn't, with screenshots.
- Judges the interface, not your content or placeholder text.

Install:

```bash
npx skills add wkocjan/skills --skill persona-lens
```

Then ask your agent `/persona-lens` to check your uncommitted change, or "persona lens the whole app".

## License

MIT
