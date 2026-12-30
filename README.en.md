<div align="center">

**English** · [Español](README.md)

<img src="assets/logo.svg" width="112" alt="42env logo: a terminal prompt with the number 42">

# 42env

**Your 42 environment, ready with a single script.**<br>
Automates the installation and configuration of the basic environment to get started in the 42 cursus: Kitty, zsh, Neovim with LazyVim, the 42 header, formatter, norminette and your everyday aliases.

![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20LTS%20(tested)-e95420?logo=ubuntu&logoColor=white) ![Bash](https://img.shields.io/badge/bash-script-15803d?logo=gnubash&logoColor=white) ![Neovim](https://img.shields.io/badge/Neovim-LazyVim-57a143?logo=neovim&logoColor=white)

<img src="img/003_kitty_term.png" width="760" alt="Kitty terminal already configured by 42env">

</div>

## What it does

- **Installs what is missing**: git, Python 3 and pip3, gcc, make, zsh, ripgrep, fd, luarocks, xclip, Kitty, Neovim, LSD, LazyGit and the Hack Nerd Font.
- **Gets Neovim ready for 42**: LazyVim with the 42 header plugin, the `c_formatter_42` formatter and `F1`–`F6` shortcuts for header, formatting, norminette, closing, saving and the file explorer.
- **Configures your shell**: zsh as the default shell, a ready-made `.zshrc` or aliases added to yours (`42gcc`, `42nt`, `ll`, `llo`, `ls`, `vi`, `picture`).
- **Configures Kitty**: Hack Nerd Font, tabs, splits and window shortcuts; and adds it to your GNOME favorites.
- **Asks for your intra username** and uses it for the C header, with the email `<username>@student.42malaga.com`.

> [!WARNING]
> Before starting, create a backup or snapshot of your virtual machine. This script is intended for your personal computer, with administrator permissions: it updates the system, installs packages and asks you to reboot at the end. Read [Before you run it](#before-you-run-it).

## Installation

Tested on [Ubuntu 22.04 LTS](https://releases.ubuntu.com/jammy/). The installer uses `apt`, `snap`, GNOME and `x86_64`/`amd64` binaries, so it is not a generic script for every distribution or architecture.

```bash
git clone https://github.com/4ndymcfly/42env.git
cd 42env
chmod +x 42env.sh
./42env.sh
```

It is recommended to keep the shell window maximized. When running the script, you will be prompted for your intra username; enter it and press Enter. This username will be used to configure the C header.

<div align="center">
  <img src="img/002_install_log.png" width="760" alt="42env installation log">
</div>

Once the process is complete, press Enter and the system will reboot (or `Ctrl+C` to exit without rebooting). After rebooting, click on the new Kitty icon, maximize the window, and run:

```bash
nvim
```

If you don't click on the installation window, the installer might prompt you to press a key: press the `space` key. The configuration will continue and finish when it asks you to press `enter`.

<table>
<tr>
<td width="50%" valign="top"><img src="img/004_lazyvim_install.png" alt="First LazyVim launch installing plugins"><br><b>First launch</b>: LazyVim installs its plugins</td>
<td width="50%" valign="top"><img src="img/006_lazyvim_install_3.png" alt="LazyVim finishing its setup"><br><b>Almost there</b>: wait a few moments</td>
</tr>
</table>

Press `F4` to close nvim (keyboard shortcut already configured).

> [!NOTE]
> The Spanish version of this documentation is [README.md](README.md). The installer in this repository prints its messages in Spanish; the installer with English messages remains available in [42env-en](https://github.com/4ndymcfly/42env-en).

## Before you run it

This is what `42env.sh` does, exactly as written in the code, so there are no surprises:

- Asks for `sudo` and keeps it alive in the background while the installation runs.
- Runs `apt-get update` and `apt-get upgrade -y`, and installs `software-properties-common`, `build-essential`, `curl`, `wget` and `unzip`.
- Installs with `apt` whatever is missing from: git, python3, pip3, gcc, make, zsh, ripgrep, fd-find, luarocks and xclip.
- Installs with `pip3`: `norminette`, `c-formatter-42` and the `neovim` Python library.
- Downloads the Hack Nerd Font (v2.3.3) and installs it into `/usr/local/share/fonts`.
- Changes your default shell to zsh with `chsh`. If you have no `.zshrc`, it copies `files/.zshrc`; if you have one, it appends the `# ALIAS 42env` block (only once).
- Installs Kitty with its official installer (`curl … | sh`) if it is missing, creates the links in `~/.local/bin`, the `.desktop` files in `~/.local/share/applications`, and sets it as the default terminal in `~/.config/xdg-terminals.list`. It copies `files/kitty.conf` to `~/.config/kitty/kitty.conf`: if Kitty was already installed and there was a configuration with no previous backup, it is kept as `kitty.conf.bak`; in every other case, the previous configuration is overwritten.
- Installs Neovim with `snap install --classic nvim` if it is missing. If LazyVim is not configured yet, it moves your current Neovim directories (`~/.config/nvim`, `~/.local/share/nvim`, `~/.local/state/nvim` and `~/.cache/nvim`) to their `.bak` versions, clones the LazyVim starter and copies `files/lazy.lua`, `files/keymaps.lua` and `files/c_formatter_42.vim`, filling in your username and email in the header. If `~/.config/nvim/lua/config/lazy.lua` already exists, it leaves that configuration alone and does not ask for your intra username.
- Adds Kitty to your GNOME favorites with `gsettings`.
- Installs LazyGit (latest release, `Linux_x86_64`) into `/usr/local/bin` and LSD (v1.1.2, `amd64` `.deb`) with `dpkg`, if they are missing.
- At the end it asks you to press Enter to reboot with `sudo reboot`; `Ctrl+C` exits without rebooting.

Also keep in mind:

- **No uninstaller**: the repository includes no way to revert this. Undoing it is manual: packages, default shell, `.zshrc` aliases, `kitty.conf`, GNOME favorites and the Neovim/Kitty `.bak` files if they were created.
- **Silenced errors**: most commands redirect their output to `/dev/null`, the script prints `OK` without checking the result, and it does not use `set -e`. If something fails, it may carry on as if nothing happened; check that each tool actually works after installing.
- **Fixed 42 Málaga email**: the header is configured as `<username>@student.42malaga.com`. If your campus is different, edit `vim.g.mail` in `~/.config/nvim/lua/config/lazy.lua` after installing.
- **X11**: the bundled Kitty configuration forces `linux_display_server x11`.

## Software

This script installs the following software if it is not already installed:

- **LazyVim** — [Neovim setup powered](https://www.lazyvim.org/) + 42 plugins (header and formatter)
- **git** — [Git Fast Version Control](https://git-scm.com/doc)
- **python3** — [Python 3.10.2](https://docs.python.org/3.10/) on Ubuntu 22.04
- **pip3** — [Package Installer for Python](https://pip.pypa.io/en/stable/)
- **zsh** — [ZSH Shell](https://www.zsh.org/)
- **ripgrep** — [Recursively searches by regex pattern](https://github.com/BurntSushi/ripgrep)
- **fd / fd-find** — [Simple alternative to 'find'](https://github.com/sharkdp/fd)
- **luarocks** — [Package manager for Lua modules](https://luarocks.org/)
- **kitty** — [GPU-based terminal emulator](https://sw.kovidgoyal.net/kitty/)
- **nerd fonts** — [Iconic font aggregator, collection, and patcher](https://www.nerdfonts.com/) | Hack Nerd Font
- **lsd** — [The next-gen ls command](https://github.com/lsd-rs/lsd)
- **lazygit** — [Simple terminal UI for git commands](https://github.com/jesseduffield/lazygit)
- Plus: gcc, make, xclip, `norminette`, `c-formatter-42`, the `neovim` Python library, keyboard shortcuts for `nvim` and `.zshrc` configuration.

## LazyVim

If you run `nvim` without specifying a file name, you will access the LazyVim main menu, allowing you to perform various actions.

<table>
<tr>
<td width="50%" valign="top"><img src="img/007_lazyvim_install_4_end.png" alt="LazyVim main menu"><br><b>LazyVim main menu</b></td>
<td width="50%" valign="top"><img src="img/020_nvim_recent_files.png" alt="Recent files in LazyVim"><br><b>Recent files</b></td>
</tr>
</table>

### Basic usage of LazyVim

LazyVim has six main keys defined for daily use that only work in NORMAL mode:

| Key | Action |
|---|---|
| `F1` | Inserts the 42 header, adds a line break, and switches the editor to Insert mode |
| `F2` | Formats the code for norminette |
| `F3` | Runs norminette with the `-R CheckForbiddenSourceHeader` flags |
| `F4` | Closes the active window / norminette / closes nvim. Equivalent to `:q` |
| `F5` | Saves the active document. Equivalent to `:w` |
| `F6` | Opens or closes the file explorer |

<table>
<tr>
<td width="50%" valign="top"><img src="img/008_header_42.png" alt="42 header inserted with F1"><br><b>F1</b>: 42 header</td>
<td width="50%" valign="top"><img src="img/011_errors_norminette.png" alt="Norminette errors shown with F3"><br><b>F3</b>: norminette errors</td>
</tr>
<tr>
<td valign="top"><img src="img/010_example_code.png" alt="Example code before formatting"><br><b>F2</b>: example code</td>
<td valign="top"><img src="img/013_norminette_ok.png" alt="Norminette with no errors"><br><b>Norminette OK</b></td>
</tr>
<tr>
<td valign="top"><img src="img/014_nvim_explorer.png" alt="LazyVim file explorer"><br><b>F6</b>: file explorer</td>
<td valign="top"><img src="img/012_fix_errors.png" alt="Fixing norminette errors"><br><b>Fixing errors</b></td>
</tr>
</table>

### Tabs in LazyVim

Every time you open a new file, it will open in a different tab, allowing you to have multiple files open and switch between them easily. It also notifies you if you are trying to close a tab without saving changes.

<table>
<tr>
<td width="50%" valign="top"><img src="img/015_nvim_tabs.png" alt="Tabs in LazyVim"><br><b>Tabs</b> per file</td>
<td width="50%" valign="top"><img src="img/016_nvim_save_alert.png" alt="Unsaved-changes warning when closing a tab"><br><b>Unsaved-changes warning</b></td>
</tr>
</table>

> [!NOTE]
> All other vim shortcuts work the same.

## Extras

### LSD (LSDeluxe)

The configuration includes the installation of LSD, which enhances terminal readability by taking advantage of the installed Nerd Fonts.

| Alias | Equivalent to |
|---|---|
| `ll` | `/usr/bin/lsd -lha --group-dirs=first` |
| `llo` | `/usr/bin/lsd -lha --group-dirs=first --permission octal` |
| `ls` | `/usr/bin/lsd --group-dirs=first` |
| `42gcc` | `gcc -Wall -Werror -Wextra` |
| `42nt` | `norminette -R CheckForbiddenSourceHeader` |
| `vi` | `/snap/bin/nvim` |
| `picture` | `kitty +kitten icat` |

<table>
<tr>
<td width="50%" valign="top"><img src="img/018_lsd_example.png" alt="LSD example with ll"><br><b>ll</b> with LSD</td>
<td width="50%" valign="top"><img src="img/019_lsd_example_octal.png" alt="LSD example with octal permissions"><br><b>llo</b>: octal permissions</td>
</tr>
</table>

### LazyGit

LazyGit is ideal for those who prefer using the terminal but want a more comfortable and faster way to manage Git without typing all the commands manually. It is especially useful for developers working with large and complex repositories, as it simplifies visualizing changes and navigating between different sections of the repository.

> Give it a try — you've got nothing to lose!

<div align="center">
  <img src="img/021_lazy_git.png" width="760" alt="LazyGit in the terminal">
</div>

## Kitty Terminal

Kitty is an excellent choice if you're looking for a terminal emulator that combines speed, customization, and advanced functionality. It's ideal for users who want to make the most of their terminal environment. Kitty allows you to split the screen into multiple terminals within the same window, facilitating multitasking without needing multiple windows.

Kitty is an open-source project with active development, meaning it receives frequent updates and continuous improvements.

### Main keyboard shortcuts

| Shortcut | Description |
| --- | --- |
| `Ctrl` + `Shift` + `Enter` | Open a new window in the current directory |
| `Ctrl` + `Shift` + `w` | Close the terminal or active window |
| `Ctrl` + `Shift` + `T` | Open a new tab in the current directory |
| `Ctrl` + `Shift` + `Alt` + `T` | Rename the tab in the current directory |
| `Ctrl` + `Shift` + `→` | Move to the tab on the right |
| `Ctrl` + `Shift` + `←` | Move to the tab on the left |
| `Ctrl` + `←` | Move to the neighboring window on the left |
| `Ctrl` + `→` | Move to the neighboring window on the right |
| `Ctrl` + `↑` | Move to the neighboring window above |
| `Ctrl` + `↓` | Move to the neighboring window below |
| `Ctrl` + `Shift` + `J` | Make the window wider |
| `Ctrl` + `Shift` + `L` | Make the window narrower |
| `Ctrl` + `Shift` + `I` | Make the window taller |
| `Ctrl` + `Shift` + `K` | Make the window shorter |
| `Shift` + `Alt` + `↑` | Scroll to the top of the scrollback buffer |
| `Shift` + `Alt` + `↓` | Scroll to the bottom of the scrollback buffer |
| `Shift` + `Alt` + `←` | Scroll one page up |
| `Shift` + `Alt` + `→` | Scroll one page down |
| `Ctrl` + `Shift` + `Z` | "Zoom": toggle between tiling or fullscreen layout |

<div align="center">
  <img src="img/017_kitty_example_01.png" width="760" alt="Kitty example with several windows">
</div>

### Image and graphic support

Kitty supports displaying images directly in the terminal, making it perfect for working with multimedia content.

Here's an example of how to display an image in Kitty:

```bash
picture photo.jpg
```

`picture` is an alias for `kitty +kitten icat`.

### Tabs

Kitty allows the use of tabs within a single window, making it easier to organize work across multiple terminal sessions. With tabs, you can keep several processes or files simultaneously opened, being able to switch between them quickly and efficiently without the need to open new windows. This optimizes screen space and enhances productivity when working in command-line environments.

<div align="center">
  <img src="img/017_kitty_example_02.png" width="760" alt="Tabs in Kitty">
</div>

## In progress...

Further improvements will be made to enhance the user experience and add more features to the script, including an alternative configuration for limited-permission users. Every improvement is welcome. If you liked it and found it useful, don't forget to give it a star.

### Thank you!
