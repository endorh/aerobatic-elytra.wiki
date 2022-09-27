Adding a flight mode requires you to write a mod. If you don't have experience programming in Java or Kotlin, you may want to learn that first.
If you don't have experience writing Forge mods, you may also want to learn how to [get started](docs.minecraftforge.net/en/1.19.x/gettingstarted/).

It is possible to add additional flight modes to the Aerobatic Elytra by compiling a mod against this one.
Unfortunately, there's no separate API artifact you can compile against.

The [Aerobatic Elytra Jetpack](github.com/endorh/aerobatic-elytra-jetpack) mod is an open source example mod showcasing how you may add more flight modes to the Aerobatic Elytra.
It provides a jetpack and hover modes, as well as a dashing feature that can be used to avoid attacks or quickly moving around, especially in hover mode.

## Compiling against Aerobatic Elytra
To compile against Aerobatic Elytra, you'll need to add its maven repository and its artifact as dependency to your build script.

<details><summary>Groovy Gradle</summary>

```Groovy
def mcVersion = "1.19.2"
def aerobaticElytraVersion = "1.0.+"

repositories {
    maven {
        url "https://maven.pkg.github.com/endorh/aerobatic-elytra"
        name = "GitHub/endorh/aerobatic-elytra"
        content {
            // Speed up dependency resolution by declaring the only contained group
            includeGroup("endorh.aerobaticelytra")
        }
        // Needed until GitHub supports unauthenticated read access to public maven repos
        credentials {
            username = "gradle" // Not relevant
            // read:packages only GitHub token published by Endor H, or use your own token
            password = "\u0067hp_SjEzHOWgAWIKVczipKZzLPPJcCMHHd1LILfK"
        }
    }
}

dependencies {
    // Aerobatic Elytra
    implementation fg.deobf("endorh.aerobaticelytra:aerobaticelytra-$mcVersion:$aerobaticElytraVersion")
}
```
</details>

<details><summary>Kotlin Gradle DSL</summary>

```Kotlin
val mcVersion = "1.19.2"
val aerobaticElytraVersion = "1.0.+"

repositories {
    maven("https://maven.pkg.github.com/endorh/aerobatic-elytra") {
        name = "GitHub/endorh/aerobatic-elytra"
        content {
            // Speed up dependency resolution by declaring the only contained group
            includeGroup "endorh.aerobaticelytra"
        }
        // Needed until GitHub supports unauthenticated read access to public maven repos
        credentials {
            username "gradle" // Not relevant
            // read:packages only GitHub token published by Endor H, or use your own token
            password "\u0067hp_SjEzHOWgAWIKVczipKZzLPPJcCMHHd1LILfK"
        }
    }
}

dependencies {
    // Aerobatic Elytra
    implementation(fg.deobf("endorh.aerobaticelytra:aerobaticelytra-$mcVersion:$aerobaticElytraVersion"))
}
```
</details>


However, you may also want to add as dependencies [Flight Core](github.com/endorh/flight-core), [Simple Config](github.com/endorh/simple-config) and [LazuLib](github.com/endorh/lazulib).
The first is a core mod providing some events Forge currently lacks, useful for changing the way players move. Simple Config makes creating config menus easier, and LazuLib can help you write the packet classes for movement sync with the server, using its `DistributedPlayerPacket` base class, as well as other math & common utils.

<details><summary>Groovy Gradle</summary>

```Groovy
def mcVersion = "1.19.2"
def aerobaticElytraVersion = "1.0.+"
def flightCoreVersion = "1.0.+"
def simpleConfigApiVersion = "1.0.0"
def simpleConfigVersion = "1.0.+"
def lazuLibVersion = "1.0.+"

repositories {
    // GitHub Packages
    def gitHubRepos = [
        "endorh/lazulib":          "endorh.util.lazulib",
        "endorh/flight-core":      "endorh.flightcore",
        "endorh/simple-config":    "endorh.simpleconfig",
        "endorh/aerobatic-elytra": "endorh.aerobaticelytra",
    ]
    gitHubRepos.each { repo, group ->
        maven {
            url "https://maven.pkg.github.com/$repo"
            name = "GitHub/$repo"
            content {
                // Speed up dependency resolution by declaring the only contained group
                includeGroup group
            }
            credentials {
                username "gradle" // Not relevant
                // read:packages only GitHub token published by Endor H, or use your own token
                password "\u0067hp_SjEzHOWgAWIKVczipKZzLPPJcCMHHd1LILfK"
            }
        }
    }
}

dependencies {
    // Aerobatic Elytra
    implementation fg.deobf("endorh.aerobaticelytra:aerobaticelytra-$mcVersion:$aerobaticElytraVersion")
    // Flight Core
    implementation fg.deobf("endorh.flightcore:flightcore-$mcVersion:$flightCoreVersion")
    // Simple Config
    compileOnly "endorh.simpleconfig:simpleconfig-$mcVersion-api:$simpleConfigApiVersion"
    runtimeOnly fg.deobf("endorh.simpleconfig:simpleconfig-$mcVersion:$simpleConfigVersion")
    // LazuLib
    implementation fg.deobf("endorh.util.lazulib:lazulib-$mcVersion:$lazuLibVersion")
}
```
</details>

<details><summary>Kotlin Gradle DSL</summary>

```Kotlin
val mcVersion = "1.19.2"
val aerobaticElytraVersion = "1.0.+"
val flightCoreVersion = "1.0.+"
val simpleConfigApiVersion = "1.0.0"
val simpleConfigVersion = "1.0.+"
val lazuLibVersion = "1.0.+"

repositories {
    // GitHub Packages
    val gitHubRepos = mapOf(
        "endorh/lazulib" to "endorh.util.lazulib",
        "endorh/flight-core" to "endorh.flightcore",
        "endorh/simple-config" to "endorh.simpleconfig",
        "endorh/aerobatic-elytra" to "endorh.aerobaticelytra",
    )
    for (repo in gitHubRepos.entries) maven("https://maven.pkg.github.com/${repo.key}") {
        name = "GitHub/${repo.key}"
        content {
            // Speed up dependency resolution by declaring the only contained group
            includeGroup(repo.value)
        }
        credentials {
            username = "gradle" // Not relevant
            // read:packages only GitHub token published by Endor H, or use your own token
            password = "\u0067hp_SjEzHOWgAWIKVczipKZzLPPJcCMHHd1LILfK"
        }
    }
}

dependencies {
    // Aerobatic Elytra
    implementation(fg.deobf("endorh.aerobaticelytra:aerobaticelytra-$mcVersion:$aerobaticElytraVersion"))
    // Flight Core
    implementation(fg.deobf("endorh.flightcore:flightcore-$mcVersion:$flightCoreVersion"))
    // Simple Config
    compileOnly("endorh.simpleconfig:simpleconfig-$mcVersion-api:$simpleConfigApiVersion")
    runtimeOnly(fg.deobf("endorh.simpleconfig:simpleconfig-$mcVersion:$simpleConfigVersion"))
    // LazuLib
    implementation(fg.deobf("endorh.util.lazulib:lazulib-$mcVersion:$lazuLibVersion"))
}
```
</details>

## Registering a Flight Mode
Aerobatic Elytra Flight Modes have their own Registry. To create your own, you must implement the `IFlightMode` interface and register your modes using a  `RegisterEvent` with the `AerobaticElytraRegistries.FLIGHT_MODE_REGISTRY_KEY` key.

You can see how the [Aerobatic Elytra Jetpack](github.com/endorh/aerobatic-elytra-jetpack/blob/1.19/src/main/java/endorh/aerobaticelytra/jetpack/common/flight/JetpackFlightModes.java) does it. You may check the same file in other branches to find out how the registering process changes in different Minecraft versions.

The Aerobatic Elytra mod also [registers its own flight mods](github.com/endorh/aerobatic-elytra/blob/1.19/src/main/java/endorh/aerobaticelytra/common/flight/mode/FlightModes.java) using the same process, and may be used as inspiration as well.

## Extra Stuff
Once you've added your flight mode, it's time to actually implement it, by implementing the methods from the `IFlightMode` interface.
You may take inspiration in how the [Aerobatic flight mode](github.com/endorh/aerobatic-elytra/blob/1.19/src/main/java/endorh/aerobaticelytra/common/flight/AerobaticFlight.java), the [vanilla Elytra flight mode](github.com/endorh/aerobatic-elytra/blob/1.19/src/main/java/endorh/aerobaticelytra/common/flight/ElytraFlight.java), the [Jetpack and Hover modes](github.com/endorh/aerobatic-elytra-jetpack/blob/1.19/src/main/java/endorh/aerobaticelytra/jetpack/common/flight/JetpackFlight.java) are implemented.

After you're able to get your flight mode working, you may also be interested in:
- [Registering your own Aerobatic Elytra abilities](github.com/endorh/aerobatic-elytra/blob/1.19/src/main/java/endorh/aerobaticelytra/common/item/IAbility.java)
- [Creating your own Elytra pose](github.com/endorh/aerobatic-elytra/blob/1.19/src/main/java/endorh/aerobaticelytra/client/render/model/IElytraPose.java)
to animate how the wings move in your flight mode
- Adding sounds to your flight mode
- [Adding a configuration menu](github.com/endorh/aerobatic-elytra/blob/1.19/src/main/java/endorh/aerobaticelytra/common/config/Config.java) for users to tweak your flight mode, using the [Simple Config](github.com/endorh/simple-config) API