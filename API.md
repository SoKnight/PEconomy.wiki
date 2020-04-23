## Some notes
**Firstly** you must add PEconomy into your project. If you use Maven, see [this page](https://github.com/SoKnight/PEconomy/wiki/Development), else you must import compiled `PEconomy.jar` into your project.

All API methods located in `ru.soknight.peconomy.PEcoAPI`, but it's not static.. You need to get API instance from PEconomy main class, see example below.
```java
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

import ru.soknight.peconomy.PEcoAPI;
import ru.soknight.peconomy.PEconomy;
import ru.soknight.peconomy.command.tool.AmountFormatter;
import ru.soknight.peconomy.database.Wallet;

public class YourMainPluginClass extends JavaPlugin {

	@Override
	public void onEnable() {
		
		// Getting API instance
		PEcoAPI api = PEconomy.getAPI();
		
		// Checks if this instance is null or not
		if(api == null) {
			// If it's null then PEconomy is not initialized
			getLogger().severe("PEconomy is not initialized.");
			
			// We need PEconomy and if it's not initialized we just disable this plugin
			Bukkit.getPluginManager().disablePlugin(this);
			// And return this method
			return;
		}
		
		// If API instance exist and PEconomy is initialized, we can use it
		// For example add amount to player's wallet
					
		Wallet wallet = api.addAmount("NiceBoy", "dollars", 1000f);
					
		// We adds 1000 dollars to NiceBoy's wallet and gets new wallet instance
		// After any transaction we must update wallet object in the database:
					
		api.updateWallet(wallet);
					
		// Okay, now we can check player's balance:
		float balance = api.getAmount("NiceBoy", "dollars");
					
		// We can format balance correctly (to x,xx format):
		String formatted = AmountFormatter.format(balance);
		
		// And finally display this balance:
		getLogger().info("NiceBoy's balance is " + formatted);
		
	}
	
}
```
## API methods
Here use can see all methods in API instance.
```java
public class PEcoAPI {
	
	/**
	 * Gets total count of wallets in the database
	 * @return Total count of wallets
	 */
	public int getWalletsCount();
	
	/**
	 * Checks if specified player is {@link Wallet} owner
	 * @param player - Name of player to check
	 * @return True if player has wallet or false if not
	 */
	public boolean hasWallet(String player);
	
	/**
	 * Gets player's wallet from the database if it's exists
	 * @param player - The potential owner of wallet
	 * @return Exist player's wallet or null if it's not exist
	 */
	public Wallet getWallet(String player);
	
	/**
	 * Updates player's wallet in the database
	 * @param wallet - Player's wallet which will be updated in the database
	 */
	public void updateWallet(Wallet wallet);
	
	/**
	 * Adds amount of specified currency to player's balance
	 * @param player - Name of target player
	 * @param currency - Target currency's ID
	 * @param amount - Amount of currency to add
	 * @return
	 * @return Player's {@link Wallet} after transaction (may be null)
	 */
	public Wallet addAmount(String player, String currency, float amount);
	
	/**
	 * Gets amount of specified currency on the player's balance
	 * @param player - Name of target player
	 * @param currency - Target currency's ID
	 * @return Amount of specified currency on the balance
	 */
	public float getAmount(String player, String currency);
	
	/**
	 * Checks if specified amount is on player's balance
	 * @param player - Name of player to check
	 * @param currency - Target currency's ID
	 * @param amount - Amount of currency to check
	 * @return True if player has this amount on him balance or false if not
	 */
	public boolean hasAmount(String player, String currency, float amount);
	
	/**
	 * Sets specified amount of currency on the player's balance
	 * @param player - Name of target player
	 * @param currency - Target currency's ID
	 * @param amount - New amount of this currency
	 * @return Player's {@link Wallet} after transaction (may be null)
	 */
	public Wallet setAmount(String player, String currency, float amount);
	
	/**
	 * Nullifies currency's balance in the player's wallet
	 * @param player - Name of target player
	 * @param currency - Target currency's ID
	 * @return Player's {@link Wallet} after transaction (may be null)
	 */
	public Wallet resetAmount(String player, String currency);
	
	/**
	 * Taking specified amount of currency from player's balance
	 * @param player - Name of target player
	 * @param currency - Target currency's ID
	 * @param amount - Amount of currency to take
	 * @return Player's {@link Wallet} after transaction (may be null)
	 */
	public Wallet takeAmount(String player, String currency, float amount);
	
	/**
	 * Gets economy transaction by ID if it has been completed
	 * @param id - Transaction's ID
	 * @return Exist transaction object or null if transaction with this ID cannot be found
	 */
	public Transaction getTransaction(int id);

	/**
	 * Saves transaction and gets her ID which will be set by database manager
	 * @param transaction - Transaction to save
	 * @return Transaction's ID from database (may be null if saving will be failed)
	 */
	public Integer saveTransaction(Transaction transaction);

        /**
	 * Gets currency instance by ID if requested currency has been initialized by PEconomy
	 * @param id - Target currency's ID
	 * @return Exist currency instance or null if currency with this ID has not been initialized
	 */
	public CurrencyInstance getCurrencyByID(String id);
	
	/**
	 * Checks if currency instance with specified ID is initialized by PEconomy or not
	 * @param id - Target currency's ID
	 * @return 'true' if this currency instance initialized or 'false' if not
	 */
	public boolean isCurrencyInitialized(String id);
}
```