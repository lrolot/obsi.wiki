# Q&A for `obsi`

> **Q. How did you make this?**
>
> **A.** I vibe-coded it using [OpenCode](https://opencode.ai) and [Textual](https://textualize.io).

> **Q. What is the "1.1% Tape" in the language bar?**
>
> **A.** That's the [VHS](https://github.com/charmbracelet/vhs) `.tape` script (`assets/demo.tape`) used to record the animated terminal preview in the README.

> **Q. What is the license?**
>
> **A.** MIT. You can freely use, modify, and distribute the code in your own projects as long as you keep the original copyright/license notice.

> **Q. How do I install `obsi`?**
>
> **A.** Follow the [Install section](https://github.com/lrolot/obsi/wiki/How-to-install-obsi) in the wiki or README.

> **Q. I don't have an Obsidian Vault. How do I make one?**
>
> **A.** Any folder containing `.md` Markdown files works—you can just create a new folder (e.g., `mkdir ~/notes`) and point `obsi` to it, or install [Obsidian](https://obsidian.md) to generate one automatically.

> **Q. The easy install command does not work. How do I fix it?**
>
> **A.** Make sure [`uv`](https://astral.sh) is installed and in your `PATH`. Once `uv` is installed, you can run `uv python install 3.11` if you don't already have Python 3.11+.

> **Q. I don't use Linux. Can I use this on other platforms?**
>
> **A.** Yes! It works on Linux, macOS, and Windows (Windows Terminal is recommended) anywhere Python 3.11+, `uv`, and Textual are supported.

> **Q. Will `obsi` mess up my existing Obsidian vault or plugins?**
>
> **A.** No. `obsi` only reads your `.md` files and `.obsidian/daily-notes.json`—it ignores `.obsidian` plugin configs and `.trash`, and never modifies anything outside the notes you edit.

> **Q. How do I switch to a different vault?**
>
> **A.** Run `obsi /path/to/another-vault`. `obsi` remembers the last vault you opened in `~/.config/obsi/config.json` and will open it automatically next time.

> **Q. Can I use `obsi` over SSH on a remote server?**
>
> **A.** Yes! Because `obsi` runs completely inside the terminal with Textual, it works smoothly over SSH—making it great for editing Markdown notes on headless servers or VPS boxes.

> **Q. How do I turn off autosave or change how fast it saves?**
>
> **A.** Press `Ctrl+Shift+A` inside `obsi` to toggle autosave on the fly, pass `--no-autosave` / `--autosave-delay SECONDS` when launching, or edit `~/.config/obsi/config.json`.

> **Q. My mouse clicks or colors look weird in the terminal. What should I do?**
>
> **A.** Use a modern terminal emulator with truecolor and mouse support—such as Kitty, Alacritty, WezTerm, Ghostty, iTerm2 (macOS), or Windows Terminal (Windows).

> **Q. What OS did you make this on?**
> 
> **A.** arch btw

> **Q. I found a bug or have a feature idea. Where should I post it?**
>
> **A.** Open an issue on the [GitHub Issues](https://github.com/lrolot/obsi/issues) tab! Keep in mind `obsi` was vibe-coded with OpenCode, so bug reports and PRs are always welcome.
