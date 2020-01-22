Miután feszültség alá helyeztük a rendszert a következő parancs fut le:

`sudo nano .bashrc`

Ami az alábbi folyamatokat hajtja végre:

![](https://github.com/gyorvaripeter/home_secure_system/blob/master/Pictures/p8.PNG)

A gomb megnyomására elindul a button.py:

    import RPi.GPIO as GPIO
    import time
    import os

    #21es GPIO port beallitva nyomogombos bevitelre(high jel kuldese) 
    GPIO.setmode(GPIO.BCM) 
    GPIO.setup(21, GPIO.IN, pull_up_down=GPIO.PUD_UP)
    while True:
        input_state = GPIO.input(21)
        if input_state == False:
            print('Button Pressed')
            #terminal parancs inditasa a gomb megnyomasara (tartalmazo mappaba
            #lepes .bashrc fajl atirasaval kerult megoldasra
            command = "python pi_face_recognition.py --cascade haarcascade_frontalface_default.xml --encodings    encodings.pickle"
            os.system(command)
            time.sleep(5)

Mindig ezzel kell kezdeni:

`sudo apt-get upgrade`

`sudo apt-get update`

Face trainelés:

`python encode_faces.py --dataset dataset --encodings encodings.pickle --detection-method hog`

Manuális kamera indítás OpenCV-vel:

`python pi_face_recognition.py --cascade haarcascade_frontalface_default.xml --encodings encodings.pickle`

Videó stream és felvétel elindítása:

`raspivid -o - -t 0 -hf -vf -w 1080 -h 768 -fps 20 | ./split.o | cvlc -vvv stream:///dev/stdin --sout '#standard{access=http,mux=ts,dst=8160}' :demux=h264`

![](https://github.com/gyorvaripeter/home_secure_system/blob/master/Pictures/p1.jpg)

![](https://github.com/gyorvaripeter/home_secure_system/blob/master/Pictures/p2.jpg)