# Prompt Skills Trio
[繁體中文](README.md) | English

Three Traditional Chinese `SKILL.md` prompt skills (`p`, `p-deep`, `p-prompt`) that align ambiguous requests in minimal turns and produce compact execution specs or copy-ready prompts. Note: all three skill files and their outputs are in Traditional Chinese (not localized to English).

## Modes & Dependencies

- [`p`](skills/p/SKILL.md) (standalone): Quick local alignment—checks 4 key degrees of freedom, replies with a 3-line default echo, and proceeds in place after confirmation.
- [`p-deep`](skills/p-deep/SKILL.md) (requires sibling [`skills/p/SKILL.md`](skills/p/SKILL.md)): For cross-repo, refactoring, or high-risk tasks—asks up to 3 key questions with defaults, then outputs a compact spec before running.
- [`p-prompt`](skills/p-prompt/SKILL.md) (requires sibling [`skills/p/SKILL.md`](skills/p/SKILL.md)): Prompt-only mode—outputs a 2–6 line plain-text prompt block for external tools and **never executes actions**.

## Requirements & Installation

Requires any Markdown-capable AI agent (POSIX shell for the install snippet; no packages or API keys). From the extracted folder containing `README.md`, run the POSIX install snippet in [README.md](README.md) to copy all three skills and `LICENSE` into `./prompt-skills`. The script aborts if `./prompt-skills` already exists (including symlinks). Before merging into a host skills directory, check for existing `p`, `p-deep`, or `p-prompt` names to avoid overwrites or trigger conflicts.

## Synthetic Example & Expected Output

Input: `/p-prompt 幫我把虛構專案「咖啡豆訂購表」的月結需求整理成給工程師看的規格` (turn a fictional coffee-bean order sheet monthly billing request into an engineering spec).

Expected output: The agent makes **no file edits or commands** and returns a 2–6 line Traditional Chinese plain-text code block stating scope, billing criteria, output format, and `<待填：...>` placeholders ready to copy.

## Safety Notices & Limitations

- **Safety constraints**: Skills omit host-level safety rules only when confirmed persistent in your host. If safety rules are absent, unconfirmed, or you paste prompts externally, explicitly include scope, no-delete, backup+hash, read-only data, and no-secrets constraints—and always review before running.
- **Sanitize before external pasting**: Remove real names, credentials, API keys, private paths, and internal data before pasting `p-prompt` outputs into external AI tools.
- **Limitations**: Pure prompts are non-enforcing; slash-command discovery, tool permissions, and sub-agent support depend on the host. Hosts that cannot resolve `../p/SKILL.md` must be given both the base skill and chosen entry in the same chat.

## License

[MIT License](LICENSE).
