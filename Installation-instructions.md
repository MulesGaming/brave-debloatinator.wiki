# Windows

1. Download the `brave_debullshitinator-policies.reg` file from the [releases](https://github.com/MulesGaming/brave-debullshitinator/releases/) page.
2. Close Brave
3. Open the file
4. There will be several warnings about how the file could be dangerous, and it will ask for administer permissions. If you do not trust me you can open the file with notepad to verify that it is not malicious.
5. You can now open Brave and to verify that the changes were applied, you can visit `brave://policy` and it should show multiple policies applied.

# Linux

## Installation script (recommended)

1. Open your terminal
2. Copy the following bash command into your terminal: `bash <(curl -s https://raw.githubusercontent.com/MulesGaming/brave-debloatinator/main/brave-bullshitinator-linux-install.sh)`
3. You can now open Brave and to verify that the changes were applied, you can visit `brave://policy` and it should show multiple policies applied.

## Installation script (manual)

1. Download `brave-bullshitinator-linux-install.sh` from [releases](https://github.com/MulesGaming/brave-debullshitinator/releases/)
2. Open your terminal
3. Type cd ~/Downloads or wherever you downloaded the file
4. Run `./brave-bullshitinator-linux-install.sh` (It may make you enter your password)
5. You can now open Brave and to verify that the changes were applied, you can visit `brave://policy` and it should show multiple policies applied.

## Command line

1. Download `brave_debullshitinator-policies.json` file from the [releases](https://github.com/MulesGaming/brave-debullshitinator/releases/) page.
2. Close Brave and open your terminal.
3. Run the following commands: `sudo mkdir /etc/brave/policies/managed -p` then `sudo cp ~/Downloads/brave_debullshitinator-policies.json /etc/brave/policies/managed` (if you download the file to a directory other than ~/Downloads you will need to change the command to match).
4. You can now open Brave and to verify that the changes were applied, you can visit `brave://policy` and it should show multiple policies applied.

## Gnome files

1. Download `brave_debullshitinator-policies.json` file from the [releases](https://github.com/MulesGaming/brave-debullshitinator/releases/) page.
2. Close Brave and open Gnome files.
3. Click on you current path bar (it will say "Home") and change the path from `/home/username` to `admin:///etc`. It will ask for your admin password.
4. Create the folder `brave`, then inside that folder a folder named `policies`, and finally a folder called `managed`.
5. Inside `managed` copy over the `brave_debullshitinator-policies.json` file you downloaded earlier.
6. You can now open Brave and to verify that the changes were applied, you can visit `brave://policy` and it should show multiple policies applied.