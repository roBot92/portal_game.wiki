# Az elvégzett munka
## Class: Field
A tesztosztály neve: **TestField  **  
_stepOffTest_: lelépés a Field-ről.  
_addNewItemOnNonHoleTest_: második Item hozzáadása úgy, hogy az első nem Hole (vagyis tényleg hozzáadódik)  
_addNewItemOnHoleTest_: második Item hozzáadása úgy, hogy az első Hole (vagyis elnyelődik)  
_addNewNullItem_: null Item hozzáadása  
_stepToNeighbourWithClosedOwnWall_: következő Field-re lépési kísérlet saját Door nélküli Wall akadályjal  
_stepToNeighbourWithOpenedOwnWall_: következő Field-re lépési kísérlet zárt és nyitott Door-ral rendelkező saját Wall akadályjal.  
_stepToNeighbourWithClosedAndOpenedOtherWall_:   következő Field-re lépési kísérlet zárt és nyitott Door-ral rendelkező szomszéd Wall akadályjal.  
_stepAtTheVoidWithoutWall_: nemlétező Field-re lépési kísérlet Wall nélkül.  
_stepToOtherFieldThroughStargate_: másik Field-re lépés Stargate-en keresztül.  
_performPickWithoutItem_: Item felvételi kísérlet tárgy nélkül.  
_performPickWithNonPickableAndPickableItem_: Item felvétel felvehető és nem felvehető tárgyal.  
_stepOnWithRemovableItem_: rálépés rálépésre törlődő Item-re  
_stepOnWithUnremovableItem_: rálépés nem törlődő Item-re.  
_testDraw_: kirajzolás tesztje.  
Menet közben talált hibák javítva.

## Class: Wall
A tesztosztály neve: **TestWall**  
_getWormHoleExitOnSpecialWall_: féreglyuk kijárat hívás erre alkalmas Wall-on.  
_getWormholeExitOnNonSpecialWall_: féreglyuk kijárat hívás erre nem alkalmas Wall-on.  
_checkDoorWithoutDoor_: Door állapotának ellenőrzése Door nélküli Wall-on.  
_checkDoorWithDoor_: Door állapotának ellenőrzése Door-ral rendelkező Wall-on.  
_setGateOnNonSpecialWall_: Stargate állítása erre nem alkalmas Wall-on.  
_setGateOnSpecialWall_: Stargate állítása erre alkalmas Wall-on.  
_drawRegularWall_: sima Wall rajzolása  
_drawDoor_: Door-ral rendelkező Wall rajzolása  
_drawStargate_: aktív Stargate-tel rendelkező Wall rajzolása  

## Class: Scale
A tesztosztály neve: **TestScale**
_stepOnTest_: rálépés kétszer, másodikra nyitás  
_onStepOffAction_: lelépés kétszer, másodikra zárás  
_dropOnTest_: rádobás kétszer, másodikra nyitás  

# Eredmény:
Parancs: mvn clean test  
-------------------------------------------------------  
 T E S T S  
-------------------------------------------------------  
Running struct_ojas.SampleTest  
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.066 sec  
Running struct_ojas.TestField  
Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.301 sec  
Running struct_ojas.TestScale  
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 sec  
Running struct_ojas.TestWall  
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.354 sec  
  
Results :  
  
Tests run: 27, Failures: 0, Errors: 0, Skipped: 0  
  
[INFO] ------------------------------------------------------------------------  
[INFO] BUILD SUCCESS  
[INFO] ------------------------------------------------------------------------  
[INFO] Total time: 6.545 s  
[INFO] Finished at: 2017-05-15T20:19:46+02:00  
[INFO] Final Memory: 16M/170M  
[INFO] ------------------------------------------------------------------------  
 
Az osztályok a vártnak megfelelően működtek, a talált bugok javításra kerültek.