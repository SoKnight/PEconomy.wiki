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
After that just add dependency:
```xml
    <dependencies>
        <!-- PEconomy -->
        <dependency>
            <groupId>com.github.SoKnight</groupId>
            <artifactId>PEconomy</artifactId>
            <version>2.1.1</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```
Done. Now you can use PEconomy as economy API, see [this](https://github.com/SoKnight/PEconomy/wiki/API) tutorial.