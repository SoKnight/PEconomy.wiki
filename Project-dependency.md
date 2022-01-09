[jitpackImg]: https://img.shields.io/jitpack/v/github/SoKnight/PEconomy?color=B440D1&label=Latest%20version&style=for-the-badge
[jitpack]: https://jitpack.io/#me.soknight/peconomy

## Introduction
You need to add plugin dependency into your project to use plugin's API for you purposes.<br>
You can use any way to got that: maven or gradle dependencies or built-in tools in your IDE.<br>
All this methods are described below.

- [Maven project](#maven-dependency)
- [Gradle project](#gradle-dependency)
- [Built-in tools](#built-in-tools-in-your-ide)

[![jitpackImg]][jitpack]

## Maven dependency
1. Add the jitpack.io repository in the `pom.xml` in your maven project:
```xml
    <repositories>
        <!-- ... Your other repositories ... -->
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
```
2. After that just add this dependency and replace the `TAG` to actual version (see the badge in [introduction](https://github.com/SoKnight/PEconomy/wiki/Development#introduction)):
```xml
    <dependencies>
        <!-- PEconomy -->
        <dependency>
            <groupId>me.soknight</groupId>
            <artifactId>peconomy</artifactId>
            <version>TAG</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```
3. Done. Now you can learn the API documentation [here](https://github.com/SoKnight/PEconomy/wiki/Developer-documentation).

## Gradle dependency
1. Add the jitpack.io repository in the `build.gradle` in your gradle project:
```gradle
    repositories {
        maven { url 'https://jitpack.io' }
    }
```
2. After that just add this dependency and replace the `TAG` to actual version (see the badge in [introduction](https://github.com/SoKnight/PEconomy/wiki/Development#introduction)):
```gradle
    dependencies {
        implementation 'me.soknight:peconomy:TAG'
    }
```
3. Done. Now you can learn the API documentation [here](https://github.com/SoKnight/PEconomy/wiki/Developer-documentation).

## Built-in tools in your IDE
1. Download the plugin JAR from the [release page](https://github.com/SoKnight/PEconomy/releases/latest).
2. You also can download the second JAR marked with `-sources` suffix. <br>
   It's a source code of this plugin and it also contains a small Javadoc.
3. Import downloaded JARs into your project using your IDE tools for dependency management.
4. Done. Now you can learn the API documentation [here](https://github.com/SoKnight/PEconomy/wiki/Developer-documentation).