Here you can see all available commands and permissions for them.

## Commands
| Command | Arguments | Description |
|---|---|---|
| `/balance` `/bal` `/money` | `[player]`  - a target player | View balance of player's wallet |
| `/pay` `/transfer` | `<player>` - a payment receiver<br>`<amount>` - an amount to transfer<br>`<currency>` - an used currency ID | Transfer funds to other player's wallet |
| `/peco help` | — | Display help page |
| `/peco add` | `<player>` - a target player<br>`<amount>` - an amount to add<br>`<currency>` - an used currency ID | Add amount to player's wallet |
| `/peco set` | `<player>` - a target player<br>`<amount>` - an amount to set<br>`<currency>` - an used currency ID | Change player's wallet balance |
| `/peco reset` | `<player>` - a target player<br>`<currency>` - an used currency ID | Nullify player's wallet balance |
| `/peco take` | `<player>` - a target player<br>`<amount>` - an amount to take<br>`<currency>` - an used currency ID | Take amount from player's wallet |
| `/peco info` | `<id>` - a transaction ID | Display information about transaction |
| `/peco history` | `[player]` - a target player<br>`[page]` - a page of history | Display last transactions history |
| `/peco reload` | — | Reload plugin configurations |

## Permissions
| Permission | Default | Description |
|---|---|---|
| `peco.command.balance` | **Everyone** | Allows to use `/balance` to view own wallet |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

Permissions is not formatted, sorry :D
```yaml
  #  +------------+
  #  |  Commands  |
  #  +------------+

  # Allows to see /peco help page
  peco.command.help:
    default: true

  # Allows to see transactions history (own)
  peco.command.history:
    default: true

  # Allows to see all history include other online wallet owner
  peco.command.history.other:
    default: op
    children:
      peco.command.history: true

  # Allows to see information about transaction (own)
  peco.command.info:
    default: true

  # Allows to see info about transactions of other online wallet owner
  peco.command.info.other:
    default: op
    children:
      peco.command.info: true

  # Allows to use /peco add command
  peco.command.add:
    default: op

  # Allows to use /peco set command
  peco.command.set:
    default: op

  # Allows to use /peco reset command
  peco.command.reset:
    default: op

  # Allows to use /peco take command
  peco.command.take:
    default: op

  # Allows to use /peco reload command
  peco.command.reload:
    default: op

  # Allows to see own balance
  peco.command.balance:
    default: true

  # Allows to see balance of other online wallet owner
  peco.command.balance.other:
    default: op
    children:
      peco.command.balance: true

  # Allows to transfer money to wallet of online player
  peco.command.pay:
    default: true

  #  +--------+
  #  |  Misc  |
  #  +--------+

  # Allows to see hided by default transaction source
  peco.transaction.sourcespy:
    default: op
```