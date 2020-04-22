# Easy economy API with more features

### Features
- Unlimited currencies amount with manual configuration for everyone
- Management players wallets with `add`, `set`, `reset` and `take` commands
- Management players wallets from your plugin with [PEconomy API](https://github.com/SoKnight/PEconomy/wiki/API)
- [Transactions API](https://github.com/SoKnight/PEconomy/wiki/Transactions) allows you to see transactions history of everyone wallet owner and see manual information for everyone transaction by her unique ID
- Plugin uses fast ORMLite DBMS for working with SQLite and MySQL databases
- Fully configurable messages and prepared English and Russian localizations
- Plugin hooks into Vault as economy provider
- Useful [placeholders](https://github.com/SoKnight/PEconomy/wiki/Placeholders) for PlaceholdersAPI

## Available messages localizations
- English ([US](https://github.com/SoKnight/PEconomy/blob/master/src/main/resources/locales/messages_en.yml))
- Russian ([RU](https://github.com/SoKnight/PEconomy/blob/master/src/main/resources/locales/messages_ru.yml))

Write me in `issues` if you can translate my plugin to other languages.

You can change messages localization to other available in your `config.yml` after first plugin loading:
```yaml
# Configuration of messages
messages:
    # Messages localization, available: [en, ru]
    locale: en
```

See plugin installation guide [here](https://github.com/SoKnight/PEconomy/wiki/Installation).

See commands and permissions [here](https://github.com/SoKnight/PEconomy/wiki/Commands-and-permissions).

You are plugins developer? See [use as dependency tutorial](https://github.com/SoKnight/PEconomy/wiki/Developing).
