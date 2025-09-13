**This page is outdated, it will be fixed in the future**

To allow a drink to be poured into the drinking flask, it must be added to the `drinkingflask:can_pour_into_flask` item tag.

By default, the item will provide no remainder (Think bottle for a potion, bowl for a stew, etc). To give a remainder, it can be added to one of the `remainder` item tags, or be registered in the API for items other than glass bottle, bowl, or bucket. If the item is not registered nor found in one of the remainder tags, but it does have a `recipeRemainder` configured, that will be used.

- [Tags](tags) - For adding simple compat
- ~~[API](api-(legacy)) - For more complex compat~~ removed in 1.21.1+

## Depending on Drinking Flask

For now, use the [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven). No additional dependencies are needed.

<details>

<summary>Example build.gradle</summary>

```groovy
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        filter {
            includeGroup "maven.modrinth"
        }
    }
}

dependencies {
    modImplementation "maven.modrinth:drinking-flask:${project.drinking_flask_version}"
}
```

</details>