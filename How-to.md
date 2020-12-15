## Testing plugin
In order to test this plugin locally, just install it according to below instructions. If you only want to use this plugin in your project, just jump to the next section: [USING PLUGIN IN A PROJECT](#using-plugin-in-a-project).

### Installing the plugin in local repository
First step is to install plugin in our local maven repository:

```bash
mvn clean install
```

### Executing plugin

After installing plugin in local repository we can run a goal of this plugin using following command:

```bash
mvn com.example:contract-docs-generator-maven-plugin:0.0.1-SNAPSHOT:contract-docs-generator
```

Since this plugin follows maven plugin naming convension it is possible to run a goal using following, shortened command:

```bash
mvn contract-docs-generator:contract-docs-generator
```

but to make above command working, we have to add _groupId_ of this plugin to _pluginGroups_ in _settings.xml_ file:

```xml
<pluginGroups>
    <pluginGroup>com.example</pluginGroup>
</pluginGroups>
```

## Using plugin in a project

This plugin can be downloaded from GitHub's packages repository, which can be found under: [E-Bank Team's packages browser](https://github.com/E-bank-Dream-team/contract-docs-generator-plugin/packages/). In order to be able to download it, you need to specify the package repository location in your project's `pom.xml` file. To do this, include add E-Bank team's package repository to the `<pluginRepositories>` like below: 

```xml
<project>
...
	<pluginRepositories>
		<pluginRepository>
			<id>github</id>
			<url>https://maven.pkg.github.com/e-bank-dream-team/contract-docs-generator-plugin</url>
			<releases>
				<enabled>true</enabled>
			</releases>
			<snapshots>
				<enabled>true</enabled>
			</snapshots>
		</pluginRepository>
	</pluginRepositories>
</project>
```

#### Package repository authentication
To make above repository available in your machine, first you have to have permissions to this repository and then you have to specify your GitHub's credentials in `settings.xml` file. You can use GitHub's personal token for this. To generate your personal access token follow the instructions at: [Creating-a-personal-access-token](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/creating-a-personal-access-token). Since then, you can put below section in `settings.xml` file:

```xml
<servers>
  <server>
    <id>github</id>
    <username>USERNAME</username>
    <password>TOKEN</password>
  </server>
</server>
```

#### Including plugin into project
To include this plugin in a project we have to add it to the build

```xml
<build>
  <plugin>
    <groupId>com.example</groupId>
    <artifactId>contract-docs-generator-maven-plugin</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <executions>
        <execution>
            <goals>
                <goal>contract-docs-generator</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <outputDirPath>target/generated-snippets</outputDirPath>
        <outputFileName>contracts.adoc</outputFileName>
    </configuration>
  </plugin>
<build>
```

#### Plugin properties
`outputDirPath` - path to where generated documentation file will be stored. Default value: `target/generated-snippets`

`outputFileName` - name of file with documentation. Default value: `contracts.adoc`