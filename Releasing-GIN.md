# Snapshots #

## 1. settings.xml:
```
<settings>
  <servers>
    <server>
      <id>sonatype-nexus-snapshots</id>
      <username>grz3gorz.nowak</username>
      <password>...</password>
    </server>
    <server>
        <id>gpg.passphrase</id>
        <passphrase>...</passphrase>
    </server>
  </servers>

  <profiles>
    <profile>
      <id>gpg</id>
      <properties>
        <gpg.executable>gpg2</gpg.executable>
        <gpg.keyname>...</gpg.keyname>
      </properties>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>gpg</activeProfile>
  </activeProfiles>
</settings>
```
## 2. Deploy

`$ ./mvnw clean deploy -Prelease`

# Releases #

## 1. settings.xml

## 2. Dry run prepare

`$ ./mvnw clean release:prepare -DdryRun=true -Prelease`

## 3. Clean up after dry run

`$ ./mvnw release:clean -Prelease`

## 4. Prepare

`$ ./mvnw release:prepare -Prelease`

## 5. Push changes

`$ git push`
`$ git push --tags`

## 3. Perform

`$ ./mvnw release:perform -Prelease`