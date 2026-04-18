<p align="center">
    <img src="https://media.forgecdn.net/attachments/description/1105855/description_a3cb008a-bb7d-46ce-87bc-6e2f913c1e34.png" width="30%">
</p>

---

## 🗂️ Quick context

Most utilities that have a trivial use are available under the `dev.xylonity.knightlib.api` package in the **common** module (so they are accesible from everywhere). Loader-specific modules (Forge, NeoForge, Fabric) only contain direct implementations of the abstractions defined in common, so you generally don't need to touch them. **Everything you need is in common.**

Other packages outside `dev.xylonity.knightlib.api` also contain abstractions and internal implementations that the API itself may rely on. For example, the built-in S2C and C2S packets are located at `dev.xylonity.knightlib.network.packets`. They are free to use, but kept outside the `api` package mainly for organizational purposes, because they may be not a plug-and-play.

Some classes include code examples and usage notes. If a utility doesn't have inline documentation or if it's complex to understand, you can always check any of [my mods](https://www.curseforge.com/members/xylonity/projects) as a real-world usage reference, or ask me personally in Discord.

---

## ☁️ How do I integrate this library into my project?
<span>Include the maven repository under your "repositories" category, and then add the knightlib jar dependency.</span>

```
repositories {
    maven {
        name = "Xylonity's vault"
        url = "https://raw.githubusercontent.com/Xylonity/maven-centralish/main/maven/"
    }

}

dependencies {
    // Forge
    modImplementation "dev.xylonity.knightlib:knightlib-forge-${minecraft_version}:${knightlib_version}"

    // Fabric
    modImplementation "dev.xylonity.knightlib:knightlib-fabric-${minecraft_version}:${knightlib_version}"

    // NeoForge (in case you're using a multiloader template)
    implementation "dev.xylonity.knightlib:knightlib-common-${minecraft_version}:${knightlib_version}"

    // Common (in case you're using a multiloader template)
    implementation "dev.xylonity.knightlib:knightlib-common-${minecraft_version}:${knightlib_version}"

    // Forge implementation example
    modImplementation "dev.xylonity.knightlib:knightlib-forge-1.20.1:1.5.0"
}
```

