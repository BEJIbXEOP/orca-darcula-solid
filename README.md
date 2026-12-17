# Darcula Solid for Orca

Dark workspace and editor colors with matching terminal palettes. Adapted from Darcula Solid by Vecheslav Druzhbin.

Requires Orca 1.4.245 or later. In **Settings → Plugins**, search the Community catalog for **Darcula Solid for Orca** by **bejibxeop**. Review the requested access before enabling it.

## Set up the palette

In Orca's appearance settings, select **Darcula Solid** for the workspace and
**Darcula Solid Editor** for the editor. Choose **System Mint (Darcula terminal)**
or **System Mint / GNOME Terminal** for the terminal. The preview below renders
the included color tokens on sample code and terminal output.

![Palette preview](images/palette.png)

For embedded languages in Vue and PHP, add **Darcula Solid Syntax** separately.
This package contains color definitions only. It runs no worker or startup command.

## Credits

An independent adaptation of [Darcula Solid by Vecheslav Druzhbin](https://github.com/vecheslav/darcula-solid).
The terminal colors are based on the System Mint palette. No affiliation with JetBrains.

## Development

Validate with `orca-ide plugin check .`. On systems where the Orca CLI is called `orca`, use that command instead.

## License

[MIT](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.txt)
