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

## 2. Prepare

`$ ./mvnw release:prepare`

## 3. Perform

`$ ./mvnw release:perform -Prelease`