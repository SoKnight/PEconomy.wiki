Here you can see all available commands and permissions for them.

## Commands
- `/peco help` - Display help page.
- `/balance|bal|money [player]` - View balance of all currencies.
- `/pay|transfer <player> <amount> <currency>` - Transfer money to other player.
- `/peco add <player> <amount> <currency>` - Add amount to balance.
- `/peco set <player> <amount> <currency>` - Change balance value.
- `/peco reset <player> <currency>` - Nullify the balance.
- `/peco take <player> <amount> <currency>` - Take amount from balance.
- `/peco history [player] [page]` - View transactions history.
- `/peco info <id>` - Display transaction info.
- `/peco reload` - Reload configurations & currencies.

## Permissions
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