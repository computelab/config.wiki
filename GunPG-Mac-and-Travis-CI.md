1. [Working with PGP signatures](http://central.sonatype.org/pages/working-with-pgp-signatures.html)
2. Install [GPG Suite](https://gpgtools.org/)
3. [OSSRH Guide](http://central.sonatype.org/pages/ossrh-guide.html)

### Local development

1. Create a key pair for signing locally. (Note ideally we want to avoid signing entirely when developing locally. But I don't know an easy way of doing it.)
2. Add the signing signatory in the file `gradle.properties` in the user's home directory. The location of this file can be specified by the $GRADLE_USER_HOME environment variable. Default is `~/.gradle/`
3. As we are adding sensitive information. Make sure only the current user has access to the `gradle.properties` file.