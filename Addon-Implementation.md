# Setup

In your `build.gradle`:

```gradle
repositories {
  maven { url = "https://api.modrinth.com/maven" }
}

dependencies {
  // Woot versioning format is MC_MAJOR.MC_MINOR.BREAKING.FIX
  // woot_version example: 20.1.1.1
  // Visit https://modrinth.com/mod/woot-revived/versions to get the latest version
  compileOnly "maven.modrinth:woot-revived:${woot_version}:api"
  localRuntime "maven.modrinth:woot-revived:${woot_version}"

  // GuideME is a required dep of Woot Revived
  // Visit https://modrinth.com/mod/guideme/versions to get the latest version
  localRuntime "maven.modrinth:guideme:${guideme_version}"
}
```

Visit [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to find more information about how to set up your workspace.

# Registering

```java
package com.example.wootaddon.compat.woot;

import wootrevived.api.IWootPlugin;
import wootrevived.api.WootPlugin;
import wootrevived.api.registrations.WootFactoryMobRegistration;
import wootrevived.api.registrations.WootUpgradeItemRegistration;

@WootPlugin
public class WootAddonPlugin implements IWootPlugin {
    @Override
    public void registerUpgradeItems(WootUpgradeItemRegistration registration){
        //TODO register upgrade items
    }

    @Override
    public void registerFactoryMobs(WootFactoryMobRegistration registration){
        //TODO register factory mobs
    }
}

```

# Features implementation

The API package includes comments in all files to explain everything.

Your IDE may not download the API sources correctly if you are using the 1.0.2-beta version or lower, as it tries to fetch the `sources` jar instead of the `api-sources` jar.

In this case, you can manually download the sources from [Modrinth](https://modrinth.com/mod/woot-revived/versions) and add them to your IDE.

### Upgrade Items

You can find examples of upgrade item implementations in the [wootrevived.woot.upgrades](https://github.com/pharuxtan/woot/tree/1.21.1/src/main/java/wootrevived/woot/upgrades) package.

### Factory Mobs

You can find examples of factory mob implementations in the [wootrevived.woot.drops.mobs](https://github.com/pharuxtan/woot/tree/1.21.1/src/main/java/wootrevived/woot/drops/mobs) package.
