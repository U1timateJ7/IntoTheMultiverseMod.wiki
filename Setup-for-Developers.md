## Fabric
To add Into the Multiverse to your project, you need to add these repositories to your `build.gradle` file:
```gradle
repositories {
    maven {
        name = 'TinTank Games'
        url = 'https://maven.tintankgames.net/'
    }
    maven {
        name = 'TerraformersMC'
        url = 'https://maven.terraformersmc.com/'
    }
    maven {
        name = 'Ladysnake Mods'
        url = 'https://maven.ladysnake.org/releases'
    }
    maven {
        name = 'CottonMC'
        url = 'https://server.bbkr.space/artifactory/libs-release'
    }
}
```
And then add Into the Multiverse as a dependency:
```gradle
dependencies {
    modImplementation "com.archedring:Multiverse:${multiverse-version}-fabric-${minecraft-version}"
}
```

## Forge
To add Into the Multiverse to your project, you need to add these repositories to your `build.gradle` file:
```gradle
repositories {
    maven {
        name = 'TinTank Games'
        url = 'https://maven.tintankgames.net/'
    }
    maven {
        url = 'https://maven.theillusivec4.top/'
    }
}
```
And then add Into the Multiverse as a dependency:
```gradle
dependencies {
    implementation fg.deobf("com.archedring:Multiverse:${multiverse-version}-forge-${minecraft-version}")
}
```