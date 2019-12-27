### Commands
- **/balance** or **/bal** or **/money** - View your balance.
- **/balance** or **/bal** or **/money <player>** - View player's balance.
- **/pay** or **/transfer <player> <amount> <wallet>** - Send money to other player.
- **/peco help** - View help page.
- **/peco add <player> <amount> <wallet>** - Add amount to wallet balance.
- **/peco set <player> <amount> <wallet>** - Set amount of wallet balance.
- **/peco reset <player> <wallet>** - Reset wallet balance to 0.
- **/peco take <player> <amount> <wallet>** - Take amount of wallet from balance.
- **/peco reload** - Reload plugin (without database).

### Permissions
- peco.help - Allows use _/peco help_ [default: all]
- peco.balance - Allows use _/balance_ [default: all]
- peco.balance.other - Allows use _/balance_ with player arg [default: operators] (contain _peco.balance_ permission as children)
- peco.pay - Allows use _/pay_ [default: all]
- peco.add - Allows use _/peco add_ [default: operators]
- peco set - Allows use _/peco set_ [default: operators]
- peco.reset - Allows use _/peco reset_ [default: operators]
- peco.take - Allows use _/peco take_ [default: operators]
- peco.reload - Allows use _/peco reload_ [default: operators]