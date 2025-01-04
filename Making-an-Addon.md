### Reference
Here is a repository with the code to an example addon: https://github.com/saperate/ElementalsExampleAddon

### Setting up your mod
* First of all, you need to setup your own mod in order to make an addon. The [fabric mod template generator](https://fabricmc.net/develop/template/) will get your project started. Usually you don't really need to change the advanced options.
* Then you can import it in your favorite IDE (If you don't know what it is, look for Intellij)

***

### Adding Elementals as a dependency
In your build.gradle file, add this to the repositories block:
```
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
```
Then, add exactly this to the dependencies block: 
```
modImplementation "maven.modrinth:elemental:${project.elemental_version}"
```
Finally, add this to the gradle.properties file. Ideally put it underneath dependencies:
```
elemental_version=ELEMENTALS_VERSION <- change this to your version
```

***

### Choosing a version
Choosing a version for your addon is very easy, just follow these steps.\
**1.0.41.2 is the first version that allows for addons**\
1. Go to the [mod page](https://modrinth.com/mod/elemental/versions) on modrinth
2. Click the version you want
3. Locate the Version ID and copy it
4. Paste it in the gradle.properties

