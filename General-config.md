## Introduction
This page describes the main configuration file of this plugin.<br>
Here you can configure the database connection, hooks, any other features and more additional things.<br>
The latest configuration file revision can be found 
[here](https://github.com/SoKnight/PEconomy/blob/master/src/main/resources/config.yml).

## Database connection setup
Firstly you should configure connection to your database.<br>
Specify an actual type of database used by you in the `type` parameter value.

Currently PEconomy has supported next types of database:
| #ID | Name | Represents |
|---|---|---|
| `sqlite` | **SQLite** | Local file |
| `mysql` | **MySQL** | Standalone server |
| `postgresql` | **PostgreSQL** | Standalone server |

Every database type has own connection preferences below the `type` key.<br>
Don't forget to change default values to your actual credentials.

## Localization selection
Next section `messages` gives you an ability to change the localization to one of default.<br>
You can learn more about that [here](https://github.com/SoKnight/PEconomy/wiki/Localization).

## Hooks configuration
Same named section represents a configuration of any hooks into external plugins.<br>
Just now my plugin only can register own [PAPI Expansion](https://github.com/SoKnight/PEconomy/wiki/PAPI-placeholders) 
and [Vault Economy service](https://github.com/SoKnight/PEconomy/wiki/Vault-economy).

## Hiding unknown currencies
If you have deleted already used currency then this currency still be displayable in the `/balance` command output.<br>
But if this option is enabled then this unknown currency will be hidden from the player wallet.

## Amount format
This option configures display of all amounts in all plugin messages.<br>
You can edit this value to change an actual format of all amounts that will be displayed in the chat.

## Holding status updating
If you doesn't want to link a player wallet to him UUID then you should ignore this section.<br>
Here you can change the wallet holding status updating method to link all player wallets to UUIDs of holder players.

## Transactions history
This section configures the transactions history plugin feature.<br>
Here you can just disable that or change the date formatting in the chat.

## Transaction source hiding
Transactions history browser also shows a source of every transaction.<br>
A transaction source means a performer of this action.

You can hide some staffs from the transactions history.<br>
If the staff's player name contains in the `staffs` list then this name will be hidden in the history browser output.<br>
The hidden name stub determined by the `value` option in this section.