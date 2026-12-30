<div align="center">

[English](README.en.md) · **Español**

<img src="assets/logo.svg" width="112" alt="Logo de 42env: un prompt de terminal con el número 42">

# 42env

**Tu entorno de 42, listo con un solo script.**<br>
Automatiza la instalación y configuración del entorno básico para empezar en el cursus de 42: Kitty, zsh, Neovim con LazyVim, header de 42, formateador, norminette y los alias del día a día.

![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20LTS%20(probado)-e95420?logo=ubuntu&logoColor=white) ![Bash](https://img.shields.io/badge/bash-script-15803d?logo=gnubash&logoColor=white) ![Neovim](https://img.shields.io/badge/Neovim-LazyVim-57a143?logo=neovim&logoColor=white)

<img src="img/003_kitty_term.png" width="760" alt="Terminal Kitty ya configurada por 42env">

</div>

## Qué hace

- **Instala lo que falta**: git, Python 3 y pip3, gcc, make, zsh, ripgrep, fd, luarocks, xclip, Kitty, Neovim, LSD, LazyGit y la Hack Nerd Font.
- **Deja Neovim listo para 42**: LazyVim con el plugin de header de 42, el formateador `c_formatter_42` y atajos `F1`–`F6` para header, formato, norminette, cerrar, guardar y explorador.
- **Configura tu shell**: zsh como shell por defecto, `.zshrc` o alias añadidos al tuyo (`42gcc`, `42nt`, `ll`, `llo`, `ls`, `vi`, `picture`).
- **Configura Kitty**: fuente Hack Nerd Font, pestañas, splits y atajos de ventana; y la añade a los favoritos de GNOME.
- **Pregunta tu usuario de la intra** y lo usa para el header de C, con el correo `<usuario>@student.42malaga.com`.

> [!WARNING]
> Antes de empezar, haz copia de seguridad o un snapshot de la máquina virtual. El script está pensado para tu ordenador personal, con permisos de administrador: actualiza el sistema, instala paquetes y al final te pide reiniciar. Lee [Antes de ejecutarlo](#antes-de-ejecutarlo).

## Instalación

Probado en [Ubuntu 22.04 LTS](https://releases.ubuntu.com/jammy/). El instalador usa `apt`, `snap`, GNOME y binarios `x86_64`/`amd64`, así que no es un script genérico para cualquier distribución o arquitectura.

```bash
git clone https://github.com/4ndymcfly/42env.git
cd 42env
chmod +x 42env.sh
./42env.sh
```

Se recomienda tener la ventana de la shell maximizada. Al ejecutarlo te pedirá tu usuario de la intra; escríbelo y pulsa Enter. Ese usuario se usará para configurar el header de C.

<div align="center">
  <img src="img/002_install_log.png" width="760" alt="Registro de instalación de 42env">
</div>

Cuando termine, pulsa Enter y el equipo se reiniciará (o `Ctrl+C` para salir sin reiniciar). Después de arrancar, abre el nuevo icono de Kitty, maximiza la ventana y ejecuta:

```bash
nvim
```

Si no pulsas con el ratón en la ventana de instalación, puede que el instalador te pida que pulses una tecla: pulsa `espacio`. La configuración continuará y finalizará cuando te solicite que pulses `enter`.

<table>
<tr>
<td width="50%" valign="top"><img src="img/004_lazyvim_install.png" alt="Primera apertura de LazyVim instalando plugins"><br><b>Primera apertura</b>: LazyVim instala sus plugins</td>
<td width="50%" valign="top"><img src="img/006_lazyvim_install_3.png" alt="LazyVim terminando de configurarse"><br><b>Casi listo</b>: espera unos instantes</td>
</tr>
</table>

Pulsa `F4` para cerrar nvim (ya tienes el acceso de teclado configurado).

> [!NOTE]
> La versión en inglés de la documentación es [README.en.md](README.en.md). El instalador de este repositorio muestra los mensajes en español; el instalador con mensajes en inglés sigue en [42env-en](https://github.com/4ndymcfly/42env-en).

## Antes de ejecutarlo

Esto es lo que hace `42env.sh`, tal cual está en el código, para que no haya sorpresas:

- Pide `sudo` y lo mantiene vivo en segundo plano mientras dura la instalación.
- Ejecuta `apt-get update` y `apt-get upgrade -y`, e instala `software-properties-common`, `build-essential`, `curl`, `wget` y `unzip`.
- Instala con `apt` lo que falte de: git, python3, pip3, gcc, make, zsh, ripgrep, fd-find, luarocks y xclip.
- Instala con `pip3`: `norminette`, `c-formatter-42` y la librería `neovim` para Python.
- Descarga la Hack Nerd Font (v2.3.3) y la instala en `/usr/local/share/fonts`.
- Cambia tu shell por defecto a zsh con `chsh`. Si no tienes `.zshrc`, copia el de `files/.zshrc`; si lo tienes, le añade el bloque `# ALIAS 42env` (una sola vez).
- Instala Kitty con su instalador oficial (`curl … | sh`) si no está, crea los enlaces en `~/.local/bin`, los `.desktop` en `~/.local/share/applications` y lo pone como terminal por defecto en `~/.config/xdg-terminals.list`. Copia `files/kitty.conf` a `~/.config/kitty/kitty.conf`: si Kitty ya estaba instalado y había una configuración sin copia previa, la guarda como `kitty.conf.bak`; en los demás casos, la configuración anterior se sobrescribe.
- Instala Neovim con `snap install --classic nvim` si no está. Si LazyVim no está configurado, mueve tus directorios actuales de Neovim (`~/.config/nvim`, `~/.local/share/nvim`, `~/.local/state/nvim` y `~/.cache/nvim`) a su versión `.bak`, clona el starter de LazyVim y copia `files/lazy.lua`, `files/keymaps.lua` y `files/c_formatter_42.vim`, sustituyendo tu usuario y correo en el header. Si ya existe `~/.config/nvim/lua/config/lazy.lua`, no toca esa configuración ni te pide el usuario de la intra.
- Añade Kitty a los favoritos de GNOME con `gsettings`.
- Instala LazyGit (última release, `Linux_x86_64`) en `/usr/local/bin` y LSD (v1.1.2, `.deb` `amd64`) con `dpkg`, si no están.
- Al final te pide pulsar Enter para reiniciar con `sudo reboot`; con `Ctrl+C` sales sin reiniciar.

Ten en cuenta también:

- **Sin desinstalador**: el repositorio no incluye forma de revertirlo. Deshacerlo es manual: paquetes, shell por defecto, alias de `.zshrc`, `kitty.conf`, favoritos de GNOME y los `.bak` de Neovim/Kitty si se crearon.
- **Errores silenciados**: la mayoría de comandos redirigen su salida a `/dev/null` y el script imprime `OK` sin comprobar el resultado, y no usa `set -e`. Si algo falla, puede seguir adelante como si nada; revisa que cada herramienta responde después de instalar.
- **Correo fijo de 42 Málaga**: el header se configura como `<usuario>@student.42malaga.com`. Si tu campus es otro, edita `vim.g.mail` en `~/.config/nvim/lua/config/lazy.lua` tras la instalación.
- **X11**: la configuración de Kitty incluida fuerza `linux_display_server x11`.

## Software

El script instala el siguiente software en el caso de que no esté instalado:

- **LazyVim** — [Neovim setup powered](https://www.lazyvim.org/) + plugins de 42 (header y formateador)
- **git** — [Git Fast Version Control](https://git-scm.com/doc)
- **python3** — [Python 3.10.2](https://docs.python.org/3.10/) en Ubuntu 22.04
- **pip3** — [Package Installer for Python](https://pip.pypa.io/en/stable/)
- **zsh** — [Shell ZSH](https://www.zsh.org/)
- **ripgrep** — [Recursively searches by regex pattern](https://github.com/BurntSushi/ripgrep)
- **fd / fd-find** — [Simple alternative to 'find'](https://github.com/sharkdp/fd)
- **luarocks** — [Package manager for Lua modules](https://luarocks.org/)
- **kitty** — [GPU based terminal emulator](https://sw.kovidgoyal.net/kitty/)
- **nerd fonts** — [Iconic font aggregator, collection, and patcher](https://www.nerdfonts.com/) | Hack Nerd Font
- **lsd** — [The next gen ls command](https://github.com/lsd-rs/lsd)
- **lazygit** — [Simple terminal UI for git commands](https://github.com/jesseduffield/lazygit)
- Además: gcc, make, xclip, `norminette`, `c-formatter-42`, la librería `neovim` de Python, atajos de teclado para `nvim` y configuración para `.zshrc`.

## LazyVim

Si ejecutas `nvim` sin ningún nombre de archivo, accederás al menú principal de LazyVim, que te permitirá realizar muchas acciones.

<table>
<tr>
<td width="50%" valign="top"><img src="img/007_lazyvim_install_4_end.png" alt="Menú principal de LazyVim"><br><b>Menú principal</b> de LazyVim</td>
<td width="50%" valign="top"><img src="img/020_nvim_recent_files.png" alt="Archivos recientes en LazyVim"><br><b>Archivos recientes</b></td>
</tr>
</table>

### Uso básico de LazyVim

En LazyVim tenemos definidas seis teclas principales para el uso diario que funcionan solo en el modo NORMAL:

| Tecla | Acción |
|---|---|
| `F1` | Inserta el header de 42, hace un salto de línea y pone el editor en modo `Insert` |
| `F2` | Formatea el código para presentarlo a la `norminette` |
| `F3` | Ejecuta `norminette` con las flags `-R CheckForbiddenSourceHeader` |
| `F4` | Cierra la ventana activa / `norminette` / cierra `nvim`. Equivale a `:q` |
| `F5` | Guarda el documento activo. Equivale a `:w` |
| `F6` | Abre o cierra el explorador de archivos |

<table>
<tr>
<td width="50%" valign="top"><img src="img/008_header_42.png" alt="Header de 42 insertado con F1"><br><b>F1</b>: header de 42</td>
<td width="50%" valign="top"><img src="img/011_errors_norminette.png" alt="Errores de norminette mostrados con F3"><br><b>F3</b>: errores de norminette</td>
</tr>
<tr>
<td valign="top"><img src="img/010_example_code.png" alt="Código de ejemplo antes de formatear"><br><b>F2</b>: código de ejemplo</td>
<td valign="top"><img src="img/013_norminette_ok.png" alt="Norminette sin errores"><br><b>Norminette OK</b></td>
</tr>
<tr>
<td valign="top"><img src="img/014_nvim_explorer.png" alt="Explorador de archivos de LazyVim"><br><b>F6</b>: explorador de archivos</td>
<td valign="top"><img src="img/012_fix_errors.png" alt="Corrigiendo errores de norminette"><br><b>Corrigiendo errores</b></td>
</tr>
</table>

### Pestañas en LazyVim

Cada archivo que se abra lo hará en pestañas distintas, lo que permite tener varios archivos abiertos y cambiar entre ellos de manera cómoda. También te indica si el archivo que estás editando no tiene salvados los cambios avisándote si intentas cerrar la pestaña.

<table>
<tr>
<td width="50%" valign="top"><img src="img/015_nvim_tabs.png" alt="Pestañas en LazyVim"><br><b>Pestañas</b> por archivo</td>
<td width="50%" valign="top"><img src="img/016_nvim_save_alert.png" alt="Aviso de cambios sin guardar al cerrar una pestaña"><br><b>Aviso</b> de cambios sin guardar</td>
</tr>
</table>

> [!NOTE]
> Todos los demás atajos de `vim` funcionan igual.

## Extras

### LSD (LSDeluxe)

La configuración incluye la instalación de LSD, ya que mejora la legibilidad en la terminal aprovechando las Nerd Fonts instaladas.

| Alias | Equivale a |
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
<td width="50%" valign="top"><img src="img/018_lsd_example.png" alt="Ejemplo de LSD con ll"><br><b>ll</b> con LSD</td>
<td width="50%" valign="top"><img src="img/019_lsd_example_octal.png" alt="Ejemplo de LSD con permisos en octal"><br><b>llo</b>: permisos en octal</td>
</tr>
</table>

### LazyGit

LazyGit es ideal para quienes prefieren usar la terminal pero quieren una forma más cómoda y rápida de manejar Git sin tener que escribir todos los comandos manualmente. Resulta especialmente útil para desarrolladores que trabajan con repositorios grandes y complejos, ya que facilita la visualización de los cambios y permite moverse ágilmente entre las distintas secciones del repositorio.

> ¡Por probarlo no pierdes nada!

<div align="center">
  <img src="img/021_lazy_git.png" width="760" alt="LazyGit en la terminal">
</div>

## Kitty Terminal

Kitty es una excelente opción si buscas un emulador de terminal que combine velocidad, personalización y funcionalidad avanzada. Es ideal para usuarios que desean aprovechar al máximo su entorno de trabajo en la terminal. Kitty permite dividir la pantalla en varias terminales dentro de una misma ventana, facilitando la multitarea sin necesidad de usar múltiples ventanas.

Kitty es un proyecto de código abierto con un desarrollo activo, lo que significa que recibe actualizaciones frecuentes y mejoras continuas.

### Atajos principales de teclado

| Atajo | Descripción |
| --- | --- |
| `Ctrl` + `Shift` + `Enter` | Abrir una nueva ventana en el directorio actual |
| `Ctrl` + `Shift` + `w` | Cierra la terminal o la ventana activa |
| `Ctrl` + `Shift` + `T` | Abrir una nueva pestaña en el directorio actual |
| `Ctrl` + `Shift` + `Alt` + `T` | Renombra la pestaña en el directorio actual |
| `Ctrl` + `Shift` + `→` | Moverse a la pestaña de la derecha |
| `Ctrl` + `Shift` + `←` | Moverse a la pestaña de la izquierda |
| `Ctrl` + `←` | Mover a la ventana vecina a la izquierda |
| `Ctrl` + `→` | Mover a la ventana vecina a la derecha |
| `Ctrl` + `↑` | Mover a la ventana vecina hacia arriba |
| `Ctrl` + `↓` | Mover a la ventana vecina hacia abajo |
| `Ctrl` + `Shift` + `J` | Hacer la ventana más ancha |
| `Ctrl` + `Shift` + `L` | Hacer la ventana más estrecha |
| `Ctrl` + `Shift` + `I` | Hacer la ventana más alta |
| `Ctrl` + `Shift` + `K` | Hacer la ventana más baja |
| `Shift` + `Alt` + `↑` | Desplazar al principio del buffer de desplazamiento |
| `Shift` + `Alt` + `↓` | Desplazar al final del buffer de desplazamiento |
| `Shift` + `Alt` + `←` | Desplazar una página hacia arriba |
| `Shift` + `Alt` + `→` | Desplazar una página hacia abajo |
| `Ctrl` + `Shift` + `Z` | "Zoom": alternar entre el diseño en mosaico o pantalla completa |

<div align="center">
  <img src="img/017_kitty_example_01.png" width="760" alt="Ejemplo de Kitty con varias ventanas">
</div>

### Soporte para imágenes y gráficos

Kitty admite el uso de gráficos y secuencias de escape, lo que permite mostrar imágenes de manera nativa dentro de la ventana.

Para usar esta funcionalidad, simplemente usa el comando:

```bash
picture imagen.jpg
```

`picture` es un alias de `kitty +kitten icat`.

### Pestañas

Kitty permite el uso de pestañas dentro de una misma ventana, facilitando la organización del trabajo en múltiples sesiones de terminal. Con las pestañas, puedes mantener varios procesos o archivos abiertos simultáneamente y cambiar entre ellos rápidamente y de forma eficiente, sin necesidad de abrir nuevas ventanas. Esto optimiza el espacio en pantalla y mejora la productividad al trabajar en entornos de línea de comandos.

<div align="center">
  <img src="img/017_kitty_example_02.png" width="760" alt="Pestañas en Kitty">
</div>

## En proceso...

Próximamente intentaré publicar el proyecto con una configuración alternativa para su ejecución en usuarios con permisos limitados. Toda mejora es bienvenida. Si te ha gustado y te ha resultado práctico, no olvides darme una estrella.

### ¡Gracias!
