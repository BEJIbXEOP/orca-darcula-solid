# Darcula Solid for Orca

Dark workspace and editor colors with matching terminal palettes. Adapted from Darcula Solid by Vecheslav Druzhbin.

Requires Orca 1.4.245 or later. In **Settings → Plugins**, search the Community catalog for **Darcula Solid for Orca** by **bejibxeop**. Review the requested access before enabling it.

## Set up the palette

Orca lets you choose workspace, editor and terminal colors independently.
In the appearance settings, select the entries for the surfaces you want to change.

| Surface | Choose | What to look for |
| --- | --- | --- |
| Workspace | **Darcula Solid** | Dark sidebars, tabs and panels with blue selection accents |
| Code editor | **Darcula Solid Editor** | A charcoal background, orange keywords and green strings |
| Terminal | **System Mint (Darcula terminal)** or **System Mint / GNOME Terminal** | White text and a 16-color ANSI palette |

Both terminal entries use the same colors. The sample below renders the editor
theme on PHP and the terminal palette on sample output.

![Darcula Solid Editor alongside the System Mint terminal and its 16 ANSI colors](images/palette.png)

## Fonts and highlighting

Choose the font family, size and weight in Orca's editor settings. The terminal
has its own font settings. Changing the theme preserves those choices.

For Vue and PHP syntax highlighting, install
[Darcula Solid Syntax](https://github.com/BEJIbXEOP/orca-darcula-solid-syntax).
The theme supplies colors. The syntax plugin identifies the tokens to color.
Darcula Solid contains only color definitions and runs no worker or startup command.

## Credits

An independent adaptation of [Darcula Solid by Vecheslav Druzhbin](https://github.com/vecheslav/darcula-solid).
The terminal colors are based on the System Mint palette. No affiliation with JetBrains.

## Development

Validate with `orca-ide plugin check .`. On systems where the Orca CLI is called `orca`, use that command instead.

## License

[MIT](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.txt)
