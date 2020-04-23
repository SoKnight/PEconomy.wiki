Here you can see plugin's placeholders for [PlaceholdersAPI](https://www.spigotmc.org/resources/placeholderapi.6245/). Plugin's PAPI identifier is `peco` and all placeholders starts with it.

## Available placeholders
- `%peco_balance_CURRENCY%` - Currency balance on the player's wallet _(`x.xx` formatted float)_
- `%peco_has_CURRENCY_AMOUNT%` - Player has specified amount of currency or not _(true/false)_

You need to replace `CURRENCY` to real target currency's ID from your `currencies.yml` configuration.

Also for second placeholder you need to replace `AMOUNT` to real amount to check. It may be **float** value with `.` as floating point or just **integer** value.

## Simply examples
- If I'm need to get player's balance for _dollars_ currency, then I just need to use `%peco_balance_dollars%` placeholder.
- If I'm need to check if player has **100,5** _euro_, then I just need to use `%peco_has_euro_100.5%`. But **notice**.. I say about `100,5` but use `100.5` in placeholder. Be carefully :)

