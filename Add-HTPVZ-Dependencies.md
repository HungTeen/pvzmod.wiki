In your build.gradle:
```
repositories {
    maven {
        url "https://www.cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}

dependencies {
    // Visit https://www.curseforge.com/minecraft/mc-mods/hungteens-plants-vs-zombies-mod/files
    // to get the latest version's mod_id
    implementation fg.deobf("curse.maven:pvz-411396:${mod_id}")
}
```

Go to [Cursemaven](https://www.cursemaven.com/) to learn more details.