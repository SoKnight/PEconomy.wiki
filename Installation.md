Installation tutorial page.
Now you can use only Maven for import PEconomy.

### Maven
1. Connect github repository for PEconomy:

`<repositories>`

`    <repository>`

`        <id>PEconomy-mvn-repo</id>`

`        <url>https://raw.github.com/SoKnight/PEconomy/mvn-repo/</url>`

`        <snapshots>`

`            <enabled>true</enabled>`

`            <updatePolicy>always</updatePolicy>`

`        </snapshots>`

`    </repository>`

`</repositories>`

2. Add dependency in your project:

`<dependencies>`

`    <!-- PEconomy API -->`

`    <dependency>`

`        <groupId>ru.soknight</groupId>`

`        <artifactId>peconomy</artifactId>`

`        <version>1.0.0</version>`

`    </dependency>`

`</dependencies>`


3. Save your _pom.yml_ and wait while PEconomy downloading.

4. Use my API!
