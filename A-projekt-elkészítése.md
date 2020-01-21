## Működése

A hálózati feszültséghez való csatlakoztatás, valamint a LED-fények tesztje után kerül üzemképes állapotba maga a rendszer.

## 1. lépés: Rasbian frissítése a legújabb verzióra

Nyissa meg a terminált és frissítse a raspberry pi csomaglistáját:

`sudo apt-get update && sudo apt-get upgrade && sudo rpi-update`

## 2. lépés: A swap méret növelése

A swap egy fájl a lemezen, amely "túlcsordulási" RAM-területként szolgál. Alapértelmezés szerint a raspberry pi swap mérete 100 MB, ami túlságosan kicsi, ami miatt az OpenCV telepítésekor a folyamat feleslegesen omlik össze. Ezt elkerülendő, növelnünk kell a swap méretet.

A swap méret növeléséhez nyissa meg a hozzá tartozó fájlt:

`sudo nano /etc/dphys-swapfile`

és szerkessze a `CONF_SWAPSIZE` változót:

`#CONF_SWAPSIZE=100`

 `CONF_SWAPSIZE=2048`

## 3. lépés: Eszközök és könyvtárak telepítése az OpenCV-hez

Ez a lépés kb. 10 percet vesz igénybe.

`sudo apt-get install build-essential cmake pkg-config`

`sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev`

`sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev`

`sudo apt-get install libxvidcore-dev libx264-dev`

`sudo apt-get install libgtk2.0-dev libgtk-3-dev`

`sudo apt-get install libatlas-base-dev gfortran`

## 4. lépés: Python3 és pip3 telepítése

Ha a Python nincs feltelepítve, a következő paranccsal telepítheti:

`sudo apt-get install python3-dev`

`sudo apt-get install python3-pip`

## 5. lépés: OpenCV 4.1.0 forráskód megszerzése

Le kell töltenie és ki kell csomagolnia a következőket:

`wget -O opencv.zip https://github.com/opencv/opencv/archive/4.1.0.zip`

`wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.1.0.zip`

`unzip opencv.zip`

`unzip opencv_contrib.zip`

A hivatalos weboldalon megtalálhatók a legutóbbi kiadások.

## 6. lépés: Numpy telepítése

A Numpy, a Pythonban való műveletek rendezésére való

`sudo pip3 install numpy`

## 7. lépés: OpenCV fordítása

Ehhez a lépéshez készítenie kell egy build mappát, ahova az összes fájl kerül.

`cd ~/opencv-4.1.0/`

`mkdir build`

`cd build`

`cmake -D CMAKE_BUILD_TYPE=RELEASE \`

 `-D CMAKE_INSTALL_PREFIX=/usr/local \`

 `-D INSTALL_PYTHON_EXAMPLES=ON \`

 `-D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib-4.1.0/modules \`

 `-D BUILD_EXAMPLES=ON ..`

Ha az OpenCV egy másik verzióját szeretné telepíteni, frissítse az elérési útvonalakat ennek megfelelően.

## 8. lépés: OpenCV buildelése

Ez a legfontosabb lépés, és akár 3 órát is igénybe vehet. A Raspberry Pi mind a négy magjának használatához írja be a következőt:

`make -j4`

Győződjön meg arról, hogy a Raspberry Pi hiba nélkül elvégzi ezt a lépést.

## 9. lépés: OpenCV telepítése

Végül, telepítse az OpenCV-t.

`sudo make install && sudo ldconfig`

Ha minden hiba nélkül történik, akkor újraindíthatja a rendszert.

`sudo reboot`

## 10. lépés: OpenCV ellenőrzése

Nyissa meg a python konzolt és importálja be a könyvtárat.

![](https://github.com/gyorvaripeter/home_secure_system/blob/master/Pictures/p3.PNG)

