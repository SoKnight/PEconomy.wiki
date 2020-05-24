Here you can see tutorial about preparing to plugin developing with usage of my PEconomy plugin.

I use only Maven and don't know how to use Gradle, sorry.

## Maven dependency
Firstly you must add PEconomy repository into your `pom.xml`:
```xml
    <repositories>
        <!-- ... Your other repositories ... -->
        <repository>
            <id>SKLibrary-mvn-repo</id>
            <url>https://github.com/SoKnight/SKLibrary/raw/mvn-repo/</url>
            <snapshots>
                <enabled>true</enabled>
                <updatePolicy>always</updatePolicy>
            </snapshots>
        </repository>
    </repositories>
```
After that just add dependency:
```xml
    <dependencies>
        <!-- PEconomy -->
        <dependency>
            <groupId>ru.soknight</groupId>
            <artifactId>peconomy</artifactId>
            <version>2.0.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```
Done. Now you can use PEconomy as economy API, see [this](https://github.com/SoKnight/PEconomy/wiki/API) tutorial.