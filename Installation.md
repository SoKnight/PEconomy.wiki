Here you can see PEconomy installation as plugin guide. If you are server admin then it's useful for you.

## Requirements
1) You must use [Spigot](https://www.spigotmc.org/) or [Paper](https://papermc.io/) **1.13.X** and above, but plugin has been tested only on **1.17.1**.
2) You need to install [SKLibrary](https://github.com/SoKnight/SKLibrary/) on your server firstly.
3) If you want use **PEconomy** with [Vault](https://www.spigotmc.org/resources/vault.34315/), you need to install it after installing. _(Optional)_
4) Also you can install [PlaceholdersAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) to use PEconomy [placeholders](https://github.com/SoKnight/PEconomy/wiki/Placeholders).
5) Finally, you need to install PEconomy plugin, see topic below.

## Installing
- PEconomy can be downloaded from [SpigotMC page](https://www.spigotmc.org/resources/peconomy.73827/) as compiled plugin _jar_
- Also you can compile plugin independently. Instruction written for Linux distribs, but for Windows it will be similar. Just follow instruction below.

## Compiling from sources
1) Download sources: `git clone https://github.com/SoKnight/PEconomy.git PEconomy`
2) Move into sources directory: `cd PEconomy`
3) Compile sources: `mvn clean install`
4) Open `PEconomy/target` and copy `peconomy-X.X.X.jar` into your server `plugins` folder
5) Restart your server