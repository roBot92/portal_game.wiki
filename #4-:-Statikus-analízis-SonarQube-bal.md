# SonarQube beüzemelése
Először kialakítottam a git projekthez az Eclipse környezetet.
Letöltöttem a SonarQube-ot és futtattam a gépemen.
A SonarQube egy komplett kódminőséget menedzselő platform, amely képes ellenőrizni kódolási konvenciókat, duplikált kódot, teszt fedettséget, kód komplexitást, potenciális hibákat és sebezhetőségeket.
Ezután parancssorban a projekt gyökérkönyvtárában az mvn sonar:sonar parancsot kiadva fut le a statikus analízis a projekten.

A parancs futtatásának eredménye:

[INFO] ANALYSIS SUCCESSFUL, you can browse http://localhost:9000/dashboard/index/portal_game:portal_game

[INFO] Note that you will be able to access the updated dashboard once the server has processed the submitted analysis report

[INFO] More about the report processing at http://localhost:9000/api/ce/task?id=AVwWmGJIv75C10jTFbeq

[INFO] Task total time: 15.558 s

[INFO] ------------------------------------------------------------------------

[INFO] BUILD SUCCESS

[INFO] ------------------------------------------------------------------------

[INFO] Total time: 20.618 s

[INFO] Finished at: 2017-05-17T15:28:24+02:00

[INFO] Final Memory: 24M/364M

[INFO] ------------------------------------------------------------------------

Ezután megnyitva a https://localhost:9000 URL-t a böngészőben megjelennek a SonarQube által jelzett hibák.
Látható, hogy 27 bug, 105 code smell és 7 vulnerability keletkezett.
Itt meg tudjuk nézni, hogy hol van a hiba a projekten, mi a hiba, és még javaslatot is kapunk a hiba javítására.

![](https://github.com/KZsolt11/ivt-lab/blob/master/18575260_1461846547201548_1297337446_o.png)

# Hibák javítása

Összesen 30 hibát javítottam ki a kódban.
9 bug-ot és 21 code smell-t.

## Bug-ok:
Controller osztály:
* keyPressed metódus switch statement-jében hiányzott egy break
* actionPerformed metódusban több helyen is rossz volt az equals függvény használata, ezek külön bugok voltak, ezért külön commit-ot kaptak.
* loadMap metódus scale attribútumára jöhet NullPointerException, ezért ellenőrizni kell, hogy null-e

Field osztály:
* performPick metódusban lista ellenőrzésnél size függvény vizsgálata helyett isEmpty függvény használata

Maze osztály:
* addPlayerToCorner metódusban f attribútum fölösleges inicializálása null-ra

## Code smell-ek:
Controller osztály:
* actionPerformed metódusban több helyen hiányzott sortörés, ezek külön code smell-ek voltak a sonarqube-ban de egy commit-ot kaptak

Field osztály:
* getNexzField metódusban két helyen is "== false" ellenőrzés helyett '!' operátor használata
* performPick metódusban üres else ág volt, amely felesleges a kódban

![](https://github.com/Farkas25/ivt-lab/blob/master/sonarqube1.png)
