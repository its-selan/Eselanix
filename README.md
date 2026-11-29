<div align="center">
  <h1>Eselanix</h1>
  <img src="https://github.com/its-selan/Eselanix/blob/main/assets/logo.png" width="300">
</div>

## About the project:
Hi! This is Eselanix.
It’s a NixOS-based distribution.
The idea is simple:
it includes features I personally wanted to see, as well as things others might appreciate.
As of Autumn 2026, the distro's main highlight is its own custom installer script that simplifies system installation (yes, hello Arch users).
The project is just getting started. I’d welcome any support or feedback.

Привет! Это Eselanix.
Это дистрибутив на базе NixOS.
Идея проста:
он включает функции, которые я сам хотел видеть, а также решения, которые могут оценить другие пользователи.
По состоянию на осень 2026 года главная особенность дистрибутива — собственный скрипт установки, упрощающий развертывание системы (да-да, привет пользователям Arch).
Проект только начинает развиваться. Буду рад любой поддержке и обратной связи.

## Build:
1. Installing Nix (if you are using NixOS, you can skip this step) Important: after this, you need to restart the terminal or run `exec $SHELL`.
    ```bash
    curl --proto '=https' --tlsv1.2 -L https://nixos.org/nix/install | sh -s -- --daemon
    ```
2. ```bash
   git clone https://github.com/its-selan/Eselanix.git
   cd Eselanix
   nix-build '<nixpkgs/nixos>' -A config.system.build.isoImage -I nixos-config=./iso.nix
   ```
3. After a successful build, the .iso file will be located in the `result/iso/` directory.
   ```bash
   ls -lh result/iso/
   ```
 
 
LICENSE: GPL-3.0
 
 
