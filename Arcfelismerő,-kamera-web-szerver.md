Miután feszültség alá helyeztük a rendszert a következő parancs fut le:

`sudo nano .bashrc`

Ami az alábbi folyamatokat hajtja végre:

![](https://github.com/gyorvaripeter/home_secure_system/blob/master/Pictures/p8.PNG)

Először is szükségünk van egy dataset mappára amiben arconként külön mappában tároljuk a hozzájuk tartozó képeket.

Nyissa meg az "encode_faces.py" fájlt.

    # A szukseges csomagok importalasa
    from imutils import paths
    import face_recognition
    import argparse
    import pickle
    import cv2
    import os

    # Az argument parser konstrualasa
    ap = argparse.ArgumentParser()
    ap.add_argument("-i", "--dataset", required=True,
        help="path to input directory of faces + images")
    ap.add_argument("-e", "--encodings", required=True,
        help="path to serialized db of facial encodings")
    ap.add_argument("-d", "--detection-method", type=str, default="cnn",
        help="face detection model to use: either `hog` or `cnn`")
    args = vars(ap.parse_args())

Először be kell importálnunk a szükséges csomagokat. Nevezetesen, ez a szkript megköveteli az `imutils`, a `face_recognition` és az OpenCV telepítését.

Innentől az `argparse` paranccsal kezeljük a parancssori argumentumokat:

* `--dataset` : Az út az adatbázisunkhoz
* `--encodings` : Arckódolásainkat abba fájlba írtuk, amelyre ez az argumentum mutat
* `--detection-method` : Mielőtt kódolhatnánk a képeken lévő arcokat, azonosítanunk kell őket. Két arcfelismeri módunk a `hog` vagy `cnn`

Most, hogy meghatároztuk az argumentumokat, ragadjuk meg az adatbázisunkban található képfájlok elérési útját (és hajtsunk végre két inicializálást):

    # Kiragadja az input kepek eleresi utjat az adatbazisbol 
    print("[INFO] quantifying faces...")
    imagePaths = list(paths.list_images(args["dataset"]))

    # Inicializalja az ismert kodok es az ismert nevek listajat
    knownEncodings = []
    knownNames = []

Innentől kezdve az adatbázis minden egyes arcát átléptetjük:

    # Lepteti a kep eleresi utjat
    for (i, imagePath) in enumerate(imagePaths):
    # Kitorli a szemely nevet a kep eleresi utjabol
    print("[INFO] processing image {}/{}".format(i + 1,
        len(imagePaths)))
    name = imagePath.split(os.path.sep)[-2]

    # Betolti az input kepet + RGB konvertalas
    # dlib ordering (RGB)
    image = cv2.imread(imagePath)
    rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

    # Detektalja a hatarolok (x, y) koordinatait
    # Osszehasonlit minden arcot az input keppel 
    boxes = face_recognition.face_locations(rgb,
        model=args["detection_method"])

    # Kiszamitja az arc korvonalait az arcon
    encodings = face_recognition.face_encodings(rgb, boxes)

    # Lepteti a kodokat
    for encoding in encodings:

        # Hozzaad minden kodot es nevet az adatbazishoz
        knownEncodings.append(encoding)
        knownNames.append(name)

A léptetésben:

* Kivonjuk a személy nevét (`name`) az elérési útból
* Betöltjük és konvertáljuk a képet `RGB`-be
* Lokalizáljuk az acokat a képen

Exportáljuk az arckódolásokat lemezre, hogy felhasználhatók legyenek az arcfelismerési szkriptünkben:

    # Leirja az arci kodokat es neveket a lemezre 
    print("[INFO] serializing encodings...")
    data = {"encodings": knownEncodings, "names": knownNames}
    f = open(args["encodings"], "wb")
    f.write(pickle.dumps(data))
    f.close()

Az arc digitális lenyomatának létrehozásához nyisson meg egy terminált, és hajtsa végre a következő parancsot:

`$ python encode_faces.py --dataset dataset --encodings encodings.pickle \`
	`--detection-method hog`

A szkript futtatása után kapni fog egy pickle fájlt.

Nyissuk meg a "pi_face_recognition.py" fájlt.

    # szukseges csomagok importalasa
    from imutils.video import VideoStream
    from imutils.video import FPS
    import face_recognition
    import argparse
    import imutils
    import pickle
    import time
    import cv2
    from gpiozero import LED
    #  argumentumparser-ral felepiteni a parncskiadast
    ap = argparse.ArgumentParser()
    ap.add_argument("-c", "--cascade", required=True,
        help = "path to where the face cascade resides")
    ap.add_argument("-e", "--encodings", required=True,
        help="path to serialized db of facial encodings")
    args = vars(ap.parse_args())

Először importáljuk a csomagokat. Két modult (VideoStream és FPS) importálunk az `imutils`-ből, valamint magát az `imutils`-t, a `face_recognition` és a `cv2` (OpenCV) fájlokat is.

    # feltoltenia mar ismert arcokkal es beagyazni az OpenCV szamara 
    # (haircascade az arc detektalashoz)
    print("[INFO] loading encodings + face detector...")
    data = pickle.loads(open(args["encodings"], "rb").read())
    detector = cv2.CascadeClassifier(args["cascade"])

    # Inicialja a streamet es elinditja a kamera bemelegiteset
    print("[INFO] starting video stream...")
    #vs = VideoStream(src=0).start() <--webkamerahoz ez kell
    vs = VideoStream(usePiCamera=True, rotation = 180, sensor_mode = 2).start()
    known = False
    time.sleep(2.0)
    led1 = LED(17)
    led2= LED(27)
    # fps szamlalo
    fps = FPS().start()

A fenti kódban a következők történnek:

* Betöltjük az arckódolások adatait (`data`)
* Iniciáljuk arcdetektorunkat a Haar kaszkád módszerrel
* Inicialjuk a `VideoStream`-et
* Elindítjuk az FPS számlálót

Képkockák rögzítése a kameráról és arcok felismerése:

    # lepked a kepkockakon a streamelt video fajlbol
    while True:
        # visszaveszi a minoseget a gyorsabb feldolgozas erdekeben
        frame = vs.read()
        frame = imutils.resize(frame, width=500)
    
        # atkonvertalja a bemeno kepkockat (1) BGR-bol greyscale-re az arc
        # detektalashoz es (2) BGR-bol RGB-re (az arc felismereshez)
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)

        # arcdetektalas a greyscale kockakbol
        rects = detector.detectMultiScale(gray, scaleFactor=1.1, 
            minNeighbors=5, minSize=(30, 30),
            flags=cv2.CASCADE_SCALE_IMAGE)

        # az OpenCV viszzadja ertekul a keret koordinatait (x,y,w,h)ben
        # de ezeken belul szukseg van(top,right,bottom,left) adatokra,szoval
        # szukseg van az ujra hozzarendelesre
        boxes = [(y, x + w, y + h, x) for (x, y, w, h) in rects]

        # kiszamitja az arcvonasok ertekeit minden egyes dobozra
        encodings = face_recognition.face_encodings(rgb, boxes)
        names = []

Az előfeldolgozási lépések között szerepel az átméretezés, amelyet szürkeárnyalatos és RGB-értékre konvertálás követ.

Most nézzük meg az arckódolást és ellenőrizzük az egyezéseket:

    # lepked az arcvonasokon
        for encoding in encodings:
            # megprobal minden egyes fejet egyeztetni az input kepekbol
            # az atkodoltakkal
            matches = face_recognition.compare_faces(data["encodings"],
                encoding)
            name = "Unknown"
        
            # hogy ha talal egyezest
            if True in matches:
                # megtalalja az archoz rendelt indexeket es inicializal
                # egy szotarat  
                matchedIdxs = [i for (i, b) in enumerate(matches) if b]
                counts = {}
            
                # lepked az indexelt talalatokon es ad egy szamot
                # minden egyes felismert archoz
                for i in matchedIdxs:
                    name = data["names"][i]
                    counts[name] = counts.get(name, 0) + 1
                
                # meghatarozza a felismertarcok legbovebb halmazat
                name = max(counts, key=counts.get)
            
            # a nev lista frissitese
            names.append(name)

A fenti kódblokk célja az arcok azonosítása.

Ezután téglalapokat rajzolunk minden arc köré, a személy nevével feltüntetve.

    # leptetes a felismert arcokon
    for ((top, right, bottom, left), name) in zip(boxes, names):
        # keret rajzolas a fej kore es nev kiirasa
        cv2.rectangle(frame, (left, top), (right, bottom),
            (0, 255, 0), 2)
        y = top - 15 if top - 15 > 15 else top + 15
        cv2.putText(frame, name, (left, y), cv2.FONT_HERSHEY_SIMPLEX,
            0.75, (0, 255, 0), 2)

    # megjeleniti a kepet a kepernyon
    cv2.imshow("Frame", frame)
    cv2.flip(frame,1)
    key = cv2.waitKey(1) & 0xFF

    if known:
        break

    # fps szamlalo frissites
    fps.update()

A dobozok és a szöveg kirajzolása után megjelenítjük a képet. Az FPS számlálót is frissítjük.

Végül tegyünk egy kis rendet és írjuk a teljesítménydiagnosztikát a terminálra:

     # idozito es az fps szamlalo megallitasa, kiirasa
     fps.stop()
     print("[INFO] elasped time: {:.2f}".format(fps.elapsed()))
     print("[INFO] approx. FPS: {:.2f}".format(fps.fps()))

     # egy kis tisztitas
     cv2.destroyAllWindows()
     vs.stop()

## Web szerver készítés

Az alábbi kód a python szkript (appCam.py), amelyet web-szerverünkön kell használni:

     from flask import Flask, render_template, Response
     app = Flask(__name__)

     # Raspberry Pi kamera modul (picamera csomag szukseges)
     from camera_pi import Camera
     import time

     @app.route("/")
     def index():
         timeNow = time.asctime( time.localtime(time.time()) )
    
         templateData = {
           'time': timeNow
         }
         return render_template('index.html', **templateData)
    
     @app.route('/camera')
     def cam():
         """Video streaming home page."""
         timeNow = time.asctime( time.localtime(time.time()) )
         templateData = {
           'time': timeNow
         }
         return render_template('camera.html', **templateData)
     def gen(camera):
         """Video streaming generator function."""
         while True:
             frame = camera.get_frame()
             yield (b'--frame\r\n'
                    b'Content-Type: image/jpeg\r\n\r\n' + frame + b'\r\n')
     @app.route('/video_feed')
     def video_feed():
         """Video streaming route. Put this in the src attribute of an img tag."""
         return Response(gen(Camera()),
                         mimetype='multipart/x-mixed-replace; boundary=frame')
     if __name__ == '__main__':
         app.run(host='0.0.0.0', port =80, debug=True, threaded=True)

Mit csinál a fenti kód:

A kódban az első lépés az, hogy az érzékelőből adatokat olvasunk a `getDHTdata()` függvény segítségével. Ezután a tényleges idő beolvasása a rendszerből. A rendelkezésre álló adatokkal a szkript visszatér a weboldalra (index.html): idő, temp és hum.

Minden alkalommal, amikor valaki „rákattint” a „/” -ra, azaz a weboldal főoldalára (index.html), GET-kérés készül;

Ezenkívül egy „/ camera” oldalt is meg lehet hívni, amikor a felhasználó látni szeretné a video streamet. Ebben az esetben az utolsó lépésben bemutatott 3 útvonalat meghívják és a `camera.html` fájl megjelenítésre kerül.

Nézzük meg az index.html, camera.html és style.css fájlokat, amelyeket felületünk felépítéséhez használunk:

     <!doctype html>
     <html>

     <head>
         <title>Home secure Live Streaming</title>
         <link rel="stylesheet" href='../static/style.css'/>
     </head>

     <body>
         <h3> Home secure Live Streaming ==> <a href="/camera" class="button">LIVE</a></h3>
         <hr>
    
         <p> @2020 Developed by Daniel, Peter</p>
     </body>

     </html>

A fenti kód az index.html fájból való, ami a camWebServer/templates mappában található.
Az alábbi kód pedig a camera.html fájból való, ami az index.html mellett található.

    <html>
      <head>
        <title>Home secure Live Streaming</title>
        <link rel="stylesheet" href='../static/style.css'/>
        <style>
        body {
            text-align: center;
        }
        </style>
      </head>
      <body>
        <h1>Home secure Live Streaming</h1>
        <h3><img src="{{ url_for('video_feed') }}" width="80%"></h3>
        <h3>{{ time }}</h3>
        <hr>
        <h3> Return to main page ==> <a href="/"class="button">RETURN</a></h3>  
        <hr>
        <p> @2020 Developed by Daniel, Peter</p>
      </body>
    </html>

Az alábbi kód a style.css fájból való ami a camWebServer/static mappában található és a weboldal megjelenéséért felel.

    body{
        background: blue;
        color: yellow;
        padding:1%
    }
    .button {
        font: bold 15px Arial;
        text-decoration: none;
        background-color: #EEEEEE;
        color: #333333;
        padding: 2px 6px 2px 6px;
        border-top: 1px solid #CCCCCC;
        border-right: 1px solid #333333;
        border-bottom: 1px solid #333333;
        border-left: 1px solid #CCCCCC;
    }

Mindezek után futtassa a python parancsfájlt a terminálon:

`sudo python3 appCam2.py`