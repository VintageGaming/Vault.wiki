# Custom VaultAPI - Abstraction Library API for Bukkit Plugins

How to include the API with Maven: 
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>com.github.VintageGaming</groupId>
        <artifactId>Vault</artifactId>
        <version>[Version]</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

How to include the API with Gradle:
```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
dependencies {
    compileOnly "com.github.VintageGaming:Vault:+"
}
```

## Implementing Custom Vault (No Change)
Implementing the Custom Vault is quite simple and hasn't changed. It requires getting the Economy, Permission, Chat, or CustomItem service from the Bukkit ServiceManager. If a Server is using the Original Vault Plugin, there will be no issues.
See the example below:

```java
package com.example.plugin;

import net.milkbowl.vault.chat.Chat;
import net.milkbowl.vault.economy.Economy;
import net.milkbowl.vault.economy.EconomyResponse;
import net.milkbowl.vault.permission.Permission;
import net.milkbowl.vault.items.api.CustomItemRegistry;

import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.plugin.RegisteredServiceProvider;
import org.bukkit.plugin.java.JavaPlugin;

public class ExamplePlugin extends JavaPlugin {
    
    private static Economy econ = null;
    private static Permission perms = null;
    private static Chat chat = null;
    private static CustomItemRegistry customItemRegistry = null;

    @Override
    public void onDisable() {
        getLogger().info(String.format("[%s] Disabled Version %s", getDescription().getName(), getDescription().getVersion()));
    }

    @Override
    public void onEnable() {
        if (!setupEconomy() ) {
            getLogger().severe(String.format("[%s] - Disabled due to no Vault dependency found!", getDescription().getName()));
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        setupPermissions();
        setupChat();
        setupCustomItems();
    }
    
    private boolean setupEconomy() {
        if (getServer().getPluginManager().getPlugin("Vault") == null) {
            return false;
        }
        RegisteredServiceProvider<Economy> rsp = getServer().getServicesManager().getRegistration(Economy.class);
        if (rsp == null) {
            return false;
        }
        econ = rsp.getProvider();
        return econ != null;
    }
    
    private boolean setupChat() {
        RegisteredServiceProvider<Chat> rsp = getServer().getServicesManager().getRegistration(Chat.class);
        chat = rsp.getProvider();
        return chat != null;
    }
    
    private boolean setupPermissions() {
        RegisteredServiceProvider<Permission> rsp = getServer().getServicesManager().getRegistration(Permission.class);
        perms = rsp.getProvider();
        return perms != null;
    }

    private boolean setupCustomItems() {
        RegisteredServiceProvider<CustomItemRegistry> rsp = getServer().getServicesManager().getRegistration(CustomItemRegistry.class);
        customItemRegistry = rsp.getProvider();
        return customItemRegistry != null;
    }
    
    public static Economy getEconomy() {
        return econ;
    }
    
    public static Permission getPermissions() {
        return perms;
    }
    
    public static Chat getChat() {
        return chat;
    }

    public static CustomItemRegistry getCustomItemRegistry() {
        return customItemRegistry;
    }
}
```

## Implementing VaultUnlocked/Vault2 Multi-Currency API -- Also Added Directly into the Main VaultAPI, but leaving Vault2 Directory for plugins implementing it already.
Implementing VaultUnlocked/Vault2 API is quite simple. It requires getting the Economy, Permission, Chat, or CustomItem service from the Bukkit ServiceManager. See the example below:

```java
package com.example.plugin;

import java.util.logging.Logger;

import net.milkbowl.vault2.chat.Chat;
import net.milkbowl.vault2.economy.Economy;
import net.milkbowl.vault2.economy.EconomyResponse;
import net.milkbowl.vault2.permission.Permission;
import net.milkbowl.vault.items.api.CustomItemRegistry;

import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.plugin.RegisteredServiceProvider;
import org.bukkit.plugin.java.JavaPlugin;

public class ExamplePlugin extends JavaPlugin {
    
    private static Economy econ = null;
    private static net.milkbowl.vault2.economy.Economy vaultUnlocked;
    private static Permission perms = null;
    private static Chat chat = null;
    private static CustomItemRegistry customItemRegistry = null;

    @Override
    public void onDisable() {
        getLogger().info(String.format("[%s] Disabled Version %s", getDescription().getName(), getDescription().getVersion()));
    }

    @Override
    public void onEnable() {
        if (!setupEconomy()) {
            getLogger().severe(String.format("[%s] - Disabled due to no Vault dependency found!", getDescription().getName()));
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        setupPermissions();
        setupChat();
        setupCustomItems();
    }
    
    private boolean setupEconomy() {
        if (getServer().getPluginManager().getPlugin("Vault") == null) {
            return false;
        }
        RegisteredServiceProvider<Economy> vault = getServer().getServicesManager().getRegistration(Economy.class);
        RegisteredServiceProvider<net.milkbowl.vault2.economy.Economy> vault2 = getServer().getServicesManager().getRegistration(net.milkbowl.vault2.economy.Economy.class);

        econ = vault.getProvider();
        vaultUnlocked = vault2.getProvider();
        return (econ != null || vaultUnlocked != null);
    }
    
    private boolean setupChat() {
        RegisteredServiceProvider<Chat> rsp = getServer().getServicesManager().getRegistration(Chat.class);
        chat = rsp.getProvider();
        return chat != null;
    }
    
    private boolean setupPermissions() {
        RegisteredServiceProvider<Permission> rsp = getServer().getServicesManager().getRegistration(Permission.class);
        perms = rsp.getProvider();
        return perms != null;
    }

    private boolean setupCustomItems() {
        RegisteredServiceProvider<CustomItemRegistry> rsp = getServer().getServicesManager().getRegistration(CustomItemRegistry.class);
        customItemRegistry = rsp.getProvider();
        return customItemRegistry != null;
    }
    
    public static Economy getEconomy() {
        return econ;
    }

    public static net.milkbowl.vault2.economy.Economy getVaultUnlocked() {
        return vaultUnlocked;
    }
    
    public static Permission getPermissions() {
        return perms;
    }
    
    public static Chat getChat() {
        return chat;
    }

    public static CustomItemRegistry getCustomItemRegistry() {
        return customItemRegistry;
    }
}
```

## Hooking into Original/Custom Vault API -- For Creating New Economy, Permissions, and CustomItem Plugins that Work with Vault
Hooking into Vault isn't Exclusively posted by them (that I've seen), so I figured I'd Include. See the example below:

```java

//For Creating Economy Plugins that Work with Vault as an Economy Provider
    public void hookIntoVaultEconomy() {
        // Check if Vault is on the server
        Plugin vault = getServer().getPluginManager().getPlugin("Vault");
        if (vault == null) {
            getLogger().info("Vault not found, Economy hook disabled.");
            return;
        }

        net.milkbowl.vault.economy.Economy economyProvider;

        // Using Original Vault Api without Vault2 Implementations
        if (vault.getDescription().getAuthors().contains("vintagegaming")) {
            //Supply VintageVault Economy Implementation
            economyProvider = new VintageVaultEconomy(this);
            getLogger().info("Using VintageVault Economy Integration.");
        }
        // Using VaultUnlocked Api -> Requires registering a vault2.economy.Economy class instead of vault.economy.Economy
        else if (vault.getDescription().getAuthors().contains("creatorfromhell")) {
            getLogger().info("Using VaultUnlocked Economy Integration.");
            getServer().getServicesManager().register(net.milkbowl.vault2.economy.Economy.class, new VaultUnlockedEconomy(), this, ServicePriority.Highest);
            return;
        }
        // Using Original Vault Api
        else {
            economyProvider = new OriginalVaultEconomy(this);
            getLogger().info("Using Original Vault Economy Integration!");
        }
        
        getServer().getServicesManager().register(net.milkbowl.vault.economy.Economy.class, economyProvider, this, ServicePriority.Highest);
    }

//For Creating Permission Plugins that Work with Vault as a Permissions Provider
    public void hookIntoVaultPermission() {
        // Check if Vault is on the server
        Plugin vault = getServer().getPluginManager().getPlugin("Vault");
        if (vault == null) {
            getLogger().info("Vault not found, hook disabled.");
            return;
        }

        // Check if a permission service is already registered.
        if (getServer().getServicesManager().getRegistration(Permission.class) != null) {
            getLogger().info("A permission plugin is already registered with Vault. Skipping hook.");
            return;
        }


        net.milkbowl.vault.permission.Permission permissionProvider;

        if (!vault.getDescription().getAuthors().contains("vintagegaming")) {
            permissionProvider = new OldVaultPermissions(this);
            getLogger().info("Using Old Vault Integration.");
        }
        else {
            permissionProvider = new NewVaultPermissions(this);
            getLogger().info("Found New Vault Integration!");
        }

        // Register Your permission provider with Vault's service manager.
        // ServicePriority.Highest means other plugins should prefer our provider if multiple are available.
        getServer().getServicesManager().register(net.milkbowl.vault.permission.Permission.class, permissionProvider, this, ServicePriority.Highest);

        getLogger().info("Successfully hooked into Vault as a permission provider!");
    }

// For Becoming a CustomItems Provider with Vault
    public void hookIntoVaultCustomItems() {
        // Check if Vault is on the server
        Plugin vault = getServer().getPluginManager().getPlugin("Vault");
        if (vault == null) {
            getLogger().info("Vault not found, hook disabled.");
            return;
        }
        // Check if it's THIS Version of Vault
        if (!vault.getDescription().getAuthors().contains("vintagegaming")) {
            RegisteredServiceProvider<CustomItemRegistry> rsp = getServer().getServicesManager().getRegistration(CustomItemRegistry.class);

            if (rsp != null) {
                CustomItemRegistry registry = rsp.getProvider();
                // We get the direct instance of your class (class that implements CustomItemProvider)
                registry.registerProvider(new MyCustomItemProvider());
            }
            getLogger().info("Hooked into Vault CustomItemsRegistry.");
        }
    }

```


