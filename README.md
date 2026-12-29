# nl-ease

A tool to easily set the night light. Simple tool written in C and the Enlightenment Foundation Libraries. It allows you to choose the color intensity thanks to **xrandr**, set a start time, end time and save the settings. \
(nl = "night light")

Designed for Bodhi Linux but it also works on other Debian-based distros with EFL development package installed.\
Supported languages: English, French, Italian, Polish, Portuguese and Spanish

>[!NOTE]
>nl-ease changes the screen color temperature through `xrandr --gamma`. Most virtual machine graphics drivers don't support gamma control, so in a VM you can explore the interface and settings, but moving the slider will usually produce no visible color change. To see nl-ease actually working, run it on real hardware.

<img width="308" height="316" alt="shot-2026-06-28_16-39-57" src="https://github.com/user-attachments/assets/bf7c9c7d-dcde-4609-8b33-53235cabc7da" />

## Installation:
It is possible, for Bodhi Linux users, to download a Debian package from: \
https://github.com/diekrz2/nl-ease/releases/tag/v1.2-1

**Install:**  `sudo apt install ./nl-ease_1.2-1_amd64.deb`

>[!IMPORTANT]
>For installation on systems other than Bodhi Linux, installing from source is recommended. If you still want to install from source on Bodhi, `libefl-dev` will be required. For distributions other than Bodhi Linux, installing from source will work using the more widely available `libefl-all-dev`.

## Installation from source:

### Requirements:

nl-ease requires an installation of EFL development package.  (Debian 12 and 13 based distros may also need: `liblua5.1-0-dev`)

### Examples of installing the EFL development package:

<ins>***Bodhi Linux 7 / Bodhi 7 legacy beta / DeBodhi 7:***</ins>
```
sudo apt update
sudo apt install libefl-dev
```
<ins>***Debian / Ubuntu:***</ins>
```
sudo apt update
sudo apt install libefl-all-dev
```

- ### Install:
  ```
  meson setup build
  ninja -C build
  sudo ninja -C build install
  ```

- ### Uninstall:
  `sudo ninja -C build uninstall`

- ### Remove config (optional):
  `sudo ninja -C build purge-config`

>[!TIP]
>Moksha or Enlightenment users can also create a personal application launcher that runs the terminal command `nl-ease --daemon` and set it as a startup application. This automates the loading of the configuration file and eliminates the need to manually launch the daemon every time the system starts.
