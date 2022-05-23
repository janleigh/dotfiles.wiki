# :wrench: <samp>SETUP</samp>

   This is step-by-step how to install these dotfiles. Just [R.T.F.M](https://en.wikipedia.org/wiki/RTFM).

   First of all, this repository contains submodules. Ensure they are updated before installing.
   ```sh
    git clone --recurse-submodules https://github.com/janleigh/dotfiles.git
    cd dotfiles && git submodule update --remote --merge
   ```

   ## :blossom: <samp>INSTALLATION (DEPENDENCIES)<samp>
   
   ### Arch Linux (and other Arch-based distributions)

   > Assuming your **AUR Helper** is [paru](https://github.com/Morganamilo/paru).

   ```sh
    paru -S bspwm sxhkd rofi neovim alacritty viewnior picom brightnessctl playerctl \
              hsetroot maim jq xclip imagemagick dunst i3lock-color xdo giph redshift --needed
   ```

   ### Debian (and other Debian-based distributions)</strong></summary>

   ```sh
    sudo apt install bspwm sxhkd rofi neovim alacritty viewnior picom brightnessctl playerctl mpd mpdris2 hsetroot maim jq xclip imagemagick xdo
   ```

   >For i3-lock and giph you need to build from source

   **``i3lock``**

   ```sh
    sudo apt install autoconf gcc make pkg-config libpam0g-dev libcairo2-dev libfontconfig1-dev libxcb-composite0-dev libev-dev libx11-xcb-dev libxcb-xkb-dev libxcb-xinerama0-dev libxcb-randr0-dev libxcb-image0-dev libxcb-util0-dev libxcb-xrm-dev libxkbcommon-dev libxkbcommon-x11-dev libjpeg-dev
   ```
   ```sh
    git clone https://github.com/Raymo111/i3lock-color.git
    cd i3lock-color
   ```
   ```sh
    ./build.sh
   ```
   ```sh
    ./install-i3lock-color.sh
   ```

   **``giph``**

   ```sh
    sudo apt install ffmpeg xdotools
   ```
   ```sh
    git clone https://github.com/phisch/giph.git
    cd giph
    sudo make install
   ```

   ## :cherry_blossom: <samp>INSTALLATION (DOTFILES)<samp>

   Then after the dependencies are installed, copy the files to it's respective folders.

   ### Fonts

   |    Font List     |
   | :--------------: |
   | [`Sarasa Mono CL`](https://github.com/be5invis/Sarasa-Gothic) |
   | [`Victor Mono`](https://github.com/rubjo/victor-mono) |
   | [`DM Sans`](https://fonts.google.com/specimen/DM+Sans) |
   | [`Material Icons`](https://github.com/google/material-design-icons/) |
   | [`Icomoon`](https://icomoon.io/) |

   > **NOTE**: Only important fonts has been listed on the table above.

   ```sh
    cp -r ./etc/fonts/* $HOME/.local/share/fonts
   ```

   ### Wallpaper

   |   File Name    |  Alias  |
   | -------------- | ------- |
   | [`personal-10.jpg`](https://github.com/janleigh/walls/blob/master/personal/personal-10.png) | Solid `#192022` background with cat ASCII art. |
   | [`personal-6.jpg`](https://github.com/janleigh/walls/blob/master/personal/personal-6.jpg) | Rocky beach. |

   > **NOTE**: Only favorite wallpapers has been listed on the table above.

   ```sh
    mkdir -p $HOME/Pictures/walls/personal && cp -r ./etc/walls/personal/personal-10.png $HOME/Pictures/walls/personal
   ```

   ### Configuration Files and Binaries

   - `rsync` method <kbd>**RECOMMENDED**</kbd>

      ```sh
       mkdir -p $HOME/.config/ && rsync -avxHAXP cfg/ $HOME/.config
       mkdir -p $HOME/.local/bin/ && rsync -avxHAXP --exclude 'bin/usr/' bin/ $HOME/.local/bin/

      # To make tabbed and chwb2 to work, you must move it to /usr/local/bin.
       sudo rsync -avxHAXP bin/usr/ /usr/local/bin/
      ```

      > **WARNING**: Ensure the `rsync` command must be correct as above.
      > 
      > |   Options   |                      Function                         |
      > | ----------- | ----------------------------------------------------- |
      > | `-a`        | Archive mode                                          |
      > | `-v`        | Verbose mode                                          |
      > | `-x`        | Don't cross filesystem boundaries                     |
      > | `-H`        | Preserve hard links                                   |
      > | `-A`        | Preserve ACLs/permissions                             |
      > | `-X`        | Preserve extended attributes                          |
      > | `-P`        | Show progress during transfer                         |
      > | `--exclude` | Exclude files matching `PATTERN`                      |

   - `cp` method

      ```sh
       mkdir -p $HOME/.config/ && cp -r ./cfg/* $HOME/.config/
       mkdir -p $HOME/.local/bin/ && cp -r ./bin/* $HOME/.local/bin/

      # To make tabbed and chwb2 to work, you must move it to /usr/local/bin.
       sudo mv $HOME/.local/bin/usr/* /usr/local/bin/
      ```

   > **DIFFERENCES**  
   > - `cp` is for duplicating stuff and by default only ensures files have unique full path names.
   > - `rsync` is for synchronizing stuff and uses size and timestamp of files to decide if they should be replaced.

   > I also recommend to not delete the **dotfiles** directory after cloning to make upgrades easier.

   ## :hibiscus: <samp>INSTALLATION (FINALIZING)<samp>

   Once finished copying the files, you might want to finalize the changes to your system.

   ### Regenerating font cache

   > This ensures all existing caches are cleared and regenerated for all installed fonts.

   ```sh
    fc-cache -v
   ```

   ### Finalizing installation

   > Lastly, log out from your current desktop session and log in into bspwm.

   </details>

   ## :rocket: <samp>MISCELLANEOUS</samp>

   ### GTK and Icon Theme

      > You can find the custom GTK theme [here](https://github.com/janleigh/gtk3). You can then apply it by changing the `gtk-theme-name` to `kizus_phocus` on your GTK3 config. For the icon theme, you can install [Zafiro Icons](https://github.com/zayronxio/Zafiro-icons/) icon theme since it suits the GTK theme

   ### Firefox Custom CSS <kbd>Suggested</kbd>

      > You can install the custom Firefox CSS by first enabling `toolkit.legacyUserProfileCustomizations.stylesheets` in `about:config` and move the contents of [`etc/firefox-css`](etc/firefox-css) to `$HOME/.mozilla/firefox/*.default-release/chrome`.

   ### Replacement Commands <kbd>Suggested</kbd>

      > Assuming you're also using my [zsh](https://www.zsh.org/) config, you might also want to install some additional dependencies to make some commands work.

      - `ls` ➜ [`exa`](https://github.com/ogham/exa)
      - `cat` ➜ [`bat`](https://github.com/sharkdp/bat)
      - `df` ➜ [`duf`](https://github.com/muesli/duf)