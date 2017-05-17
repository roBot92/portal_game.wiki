## Maven:

Eclipse környezetben dolgoztam a projekttel.

Az alkalmazásban nem volt semmilyen build keretrendszer.

Az Eclipse lehetőséget biztosít, hogy a projektet maven-né konvertáljuk.

Létrejött a mavenhez szükséges **pom.xml** fájl:
```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>portal_game</groupId>
  <artifactId>portal_game</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <build>
    <plugins>
      <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.5.1</version>
        <configuration>
          <source/>
          <target/>
        </configuration>
      </plugin>
    </plugins>
  </build>
  <dependencies>
		<!-- https://mvnrepository.com/artifact/junit/junit -->
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.4</version>
		</dependency>
		<!-- https://mvnrepository.com/artifact/org.mockito/mockito-all -->
		<dependency>
			<groupId>org.mockito</groupId>
			<artifactId>mockito-core</artifactId>
			<version>2.2.0</version>
			<scope>test</scope>
		</dependency>
  </dependencies>
</project>

```

Itt látható, hogy a maven projekt azonosításához két ID szükséges, ArtifactID és GroupID.

Itt lehet megadni a különböző függőségeket, amiket a programunkban használunk,

ezért két dependency-t hoztam létre: JUnit és Mockito.

Majd a rootba egy "mvn clean install" paranccsal fejeztem be a feladatot.

## Travis:
A travis beüzemeléséhez, szükséges volt egy fájl létrehozni a projektbe.

.travis.yml: a travis innen tudja a különböző konfigurációkat, hogy tudja futtatni a teszteket a projektre.

.travis.yml fájl tartalma:

```
language: java
jdk:
- oraclejdk8
cache:
directories:
- $HOME/.m2
```

Látható, hogy meg kell adni neki egy nyelvet, amin a programunk íródott.

Megmondjuk még azt is neki, hogy milyen java verziót használunk.

Ezt eltároljuk a cache-be, hogy ne kelljen mindig letölteni.

Ezek után sikeresen tudjuk futtatni a travis-t.