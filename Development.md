[![Release](https://jitpack.io/v/SoKnight/PEconomy.svg)](https://jitpack.io/#SoKnight/PEconomy)

Here you can see tutorial about preparing to plugin developing with usage of my PEconomy plugin.

I use only Maven and don't know how to use Gradle, sorry.

## Maven dependency
Firstly you must add PEconomy repository into your `pom.xml`:
```xml
    <repositories>
        <!-- ... Your other repositories ... -->
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
```
After that just add dependency (**replace `TAG` to latest version (see above)**):
```xml
    <dependencies>
        <!-- PEconomy -->
        <dependency>
            <groupId>com.github.SoKnight</groupId>
            <artifactId>PEconomy</artifactId>
            <version>TAG</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```
Done. Now you can use PEconomy as economy API, see [this](https://github.com/SoKnight/PEconomy/wiki/API) tutorial.