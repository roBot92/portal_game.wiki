## JaCoCo  

JUnit tesztek kódlefedettségének mérésére a JaCoCo eszközt használtam.
A JaCoCo muködéséhez az alábbi kódrészleteket kell a pom.xml fájlba illeszteni.  
A dependencies tagen belülre:
````````````<dependency>
<groupId>org.jacoco</groupId>  
<artifactId>jacoco-maven-plugin</artifactId>  
<version>0.7.9</version>  
</dependency>  
````````````
A build/plugins tagen belülre:  
````````````<plugin>
<groupId>org.jacoco</groupId>  
<artifactId>jacoco-maven-plugin</artifactId>  
<version>0.7.9</version>  
<executions>  
<execution>  
<id>default-prepare-agent</id>  
<goals>  
<goal>prepare-agent</goal>  
</goals>  
</execution>  
<execution>  
<id>default-report</id>  
<phase>prepare-package</phase>  
<goals>  
<goal>report</goal>  
</goals>  
</execution>  
<execution>  
<id>default-check</id>  
<goals>  
<goal>check</goal>  
</goals>  
<configuration>  
<rules>  
<rule implementation="org.jacoco.maven.RuleConfiguration">  
<element>BUNDLE</element>  
<limits>  
<limit implementation="org.jacoco.report.check.Limit">  
<counter>COMPLEXITY</counter>  
<value>COVEREDRATIO</value>  
<minimum>0.00</minimum>  
</limit>  
</limits>  
</rule>  
</rules>  
</configuration>  
````````````************************************************************************************************
A Maven plugin csak bizonyos fázisokban aktiválódik, így a parancssorból mvn verify segítségével futtatva fog
elindulni a fedettség mérése a tesztfuttatások során.  
Az elkészült jelentést megtekinthetjük a /target/site/jacoco mappában található index.html-ban.  

![](https://drive.google.com/file/d/0B72EnPHFtcxoRlVWbENHV2ptV00/view?usp=sharing)

## Tesztlefedettség alapján tesztkészlet bővítése
A következő tesztosztályokat ill. teszteket készítettem el:  
### TestStargate  
wormHoleWithNoExitTest  
wormHoleWithExitTest
### TestHole  
onStepActionTest  
onDropActionTest  
### TestZPM  
onStepActionTest  
### TestBullet  
firingTest  
### TestWall  
setGateOnSpecialWall (kiegészítés)  
drawRegularWall  (kiegészítés)  
### TestReplicator  
collectZPMTest  
dieTest  
stepTest  
canNotStepTest  
### TestMaze  
addRandomZPMTest  
addPlayerToCornerTest  
addZPMTest  
addBoxTest  
addWallTest  
addHoleTest  
addWallWithDoorTest  
### TestPlayer  
stepTest  
turnTest  
pickUpTest  
putDownTest  
collectZPMTest  
dieTest  
changeBulletTypeTest  




