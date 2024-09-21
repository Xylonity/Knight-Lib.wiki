<p align="center">
    <img src="https://media.forgecdn.net/attachments/description/1105855/description_a3cb008a-bb7d-46ce-87bc-6e2f913c1e34.png" width="40%">
</p>

<br><br>

<span style="font-size:14px;font-family:verdana">This mod is a shared code library. Its main function, for my mods, is to add the _"Great Chalice"_ block, along with a few additional utilities. However, you're welcome to use this library in your own projects.</span>

<br>

### Why "Knight Lib"?
As I’m developing several mods (with more coming, especially related to the Knight Quest series), I decided that making the "Great Chalice" a mandatory dependency would prevent code duplication and provide a unified block for all my mods to use.

<br>

### Why should you use this library over others? 

I’ve noticed many public _libraries_ and _APIs_ are either poorly documented or overloaded with unnecessary functionality/code. Here, I focus on clear documentation and useful features, making it lightweight and easy to use. It’s **compatible** with multiloader projects, giving access to _specific loaders_ and the _common_ class.

<br><br>

## **How do I integrate this library into my project?**

<br>

<span style="font-size:14px;font-family:verdana">All you need are a few lines added into your build.gradle script.</span>

```
repositories {
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}

dependencies {
    implementation fg.deobf("curse.maven:knight-lib-1105855:<file-id>")
}
```

