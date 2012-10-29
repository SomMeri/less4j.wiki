## 1. Documentation
* Update wiki and readme.md.
* Add the next version to the [released versions](https://github.com/SomMeri/less4j/wiki/Released-Versions) page.
* Update maven dependency version number in readme.md.

## 2. Maven Central Release
Create, tag and upload jar:
* `mvn clean release:prepare -Dusername=<Github Username> -Dpassword=<Github Password>`
* `mvn release:perform -Dgpg.passphrase=<pgp passphrase>`

Finish release in maven central: 
* Log into Sonatype Nexus: https://oss.sonatype.org/index.html.
* Click "Staging Repositories".
* Close the artifact.
* Release the artifact.

## 3. Tag Wiki

## 4. Release Command Line Version
