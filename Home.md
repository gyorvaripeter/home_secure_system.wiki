## Néhány szó a projektről

Házi biztonsági rendszer Raspberry Pi-vel. Csengetés után a program egy kamera segítségével észleli a bejárati ajtónál álló személyt. Ha ennek a bizonyos személynek az arca nem szerepel a rendszer adatbázisában, a program emailt küldd a ház tulajdonosának, mellékelve egy képpel. Más esetben, ha a személy szerepel a nyilvántartásban, a rendszer kinyitja a zárat.
A kamera élő képe elérhető az alábbi weboldalon: [mikroelektro.ngrok.io](http://mikroelektro.ngrok.io/)

## Mi az a Raspberry

A Raspberry Pi egy bankkártya méretű, egyetlen áramköri lapra integrált, egykártyás számítógép, amelyet az Egyesült Királyságban fejlesztettek oktatási célokra. A gép különböző Linux-disztribúciókkal működtethető, illetve elérhető egy RISC OS verzió is. Az eredeti két változat (A és B) kiadása óta már több továbbfejlesztése is kiadásra került. A hivatalosan ajánlott operációs rendszer a laphoz a Raspbian, ami a Debian Linux kifejezetten Raspberry Pi-re optimalizált változata.

## Tanulságok

Számos új dolgot ismertünk meg amíg ezzel a projekttel foglalkoztunk. Korábban sosem foglalkoztunk Raspberry-vel, ezért ennek ismeretét is el kellett sajátítanunk az alapoktól kezdve. Hasonló cipőben jártunk a GitHubbal is. Rengeteg időt kellett rászánnunk, hogy megtanuljuk az eszközök, a programok és a weboldalak használatát.

## Továbbfejlesztési lehetőségek

* SMS email helyett
* Több kamera a hálózatban (beltéri, kültéri)
* Mozgásérzékelős riasztó rendszer
* Mobilapp
* Mágneses zár (LED-ek helyett)
* Biztonság fokozása a felismerés szintjén
* Kialakítás fejlesztése

![](https://github.com/gyorvaripeter/home_secure_system/blob/master/Pictures/p1.jpg)

![](https://github.com/gyorvaripeter/home_secure_system/blob/master/Pictures/p2.jpg)