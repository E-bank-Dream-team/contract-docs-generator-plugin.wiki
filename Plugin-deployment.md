 ## Deploying plugin to package repository
To deploy this plugin to remote package repository or to deploy newer version of it, follow below instructions.

### Package repository authentication

Make sure you have access to GitHub's package repository. Instructions how to authenticate to our GitHub's package repository can be found at: [Package repository authentication](https://github.com/E-bank-Dream-team/contract-docs-generator-plugin/wiki/How-to#package-repository-authentication) section of this documentation.

### Deploying the package

#### Configuration

If you want to deploy this plugin to package repository, make sure the repository is configured in `pom.xml`. You may need to add following repository configuration in case of E-Bank Team's GitHub repository:

```xml
<distributionManagement>
	<repository>
		<id>github</id>
		<name>GitHub E-Bank Dream Team Apache Maven Packages</name>
		<url>https://maven.pkg.github.com/e-bank-dream-team/contract-docs-generator-plugin</url>
	</repository>
</distributionManagement>
```

To deploy this plugin to other repository, just use proper repository location and make sure you are authenticated.

#### Deploying plugin
After executing following command from project main folder:

```bash
mvn deploy
```

new version of this plugin will be deployed in GitHub's package repository and can be found [HERE](https://github.com/E-bank-Dream-team/contract-docs-generator-plugin/packages/534826). If you cannot see it, just browse for proper package in [package browser](https://github.com/E-bank-Dream-team/contract-docs-generator-plugin/packages).