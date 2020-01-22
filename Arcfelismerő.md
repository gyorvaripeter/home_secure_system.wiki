Először is szükségünk van egy dataset mappára amiben arconként külön mappában tároljuk a hozzájuk tartozó képeket.

Nyissa meg az "encode_faces.py" fájlt.

    `# A szukseges csomagok importalasa`
    `from imutils import paths`
    `import face_recognition`
    `import argparse`
    `import pickle`
    `import cv2`
    `import os`

    `# Az argument parser konstrualasa`
    `ap = argparse.ArgumentParser()`
    `ap.add_argument("-i", "--dataset", required=True,`
        `help="path to input directory of faces + images")`
    `ap.add_argument("-e", "--encodings", required=True,`
        `help="path to serialized db of facial encodings")`
    `ap.add_argument("-d", "--detection-method", type=str, default="cnn",`
        `help="face detection model to use: either `hog` or `cnn`")`
    `args = vars(ap.parse_args())`

Először be kell importálnunk a szükséges csomagokat. Nevezetesen, ez a szkript megköveteli az `imutils`, a `face_recognition` és az OpenCV telepítését.

Innentől az `argparse` paranccsal kezeljük a parancssori argumentumokat:

* `--dataset` : Az út az adatbázisunkhoz
* `--encodings` : Arckódolásainkat abba fájlba írtuk, amelyre ez az argumentum mutat
* `--detection-method` : Mielőtt kódolhatnánk a képeken lévő arcokat, azonosítanunk kell őket. Két arcfelismeri módunk a `hog` vagy `cnn`

Most, hogy meghatároztuk az argumentumokat, ragadjuk meg az adatbázisunkban található képfájlok elérési útját (és hajtsunk végre két inicializálást):

    `# Kiragadja az input kepek eleresi utjat az adatbazisbol `
    `print("[INFO] quantifying faces...")`
    `imagePaths = list(paths.list_images(args["dataset"]))`

    `# Inicializalja az ismert kodok es az ismert nevek listajat`
    `knownEncodings = []`
    `knownNames = []`

Innentől kezdve az adatbázis minden egyes arcát átléptetjük:

    `# Lepteti a kep eleresi utjat`
    `for (i, imagePath) in enumerate(imagePaths):`
    `# Kitorli a szemely nevet a kep eleresi utjabol`
    `print("[INFO] processing image {}/{}".format(i + 1,`
        `len(imagePaths)))`
    `name = imagePath.split(os.path.sep)[-2]`

    `# Betolti az input kepet + RGB konvertalas`
    `# dlib ordering (RGB)`
    `image = cv2.imread(imagePath)`
    `rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)`

    `# Detektalja a hatarolok (x, y) koordinatait`
    `# Osszehasonlit minden arcot az input keppel `
    `boxes = face_recognition.face_locations(rgb,`
        `model=args["detection_method"])`

    `# Kiszamitja az arc korvonalait az arcon`
    `encodings = face_recognition.face_encodings(rgb, boxes)`

    `# Lepteti a kodokat`
    `for encoding in encodings:`

        `# Hozzaad minden kodot es nevet az adatbazishoz`
        `knownEncodings.append(encoding)`
        `knownNames.append(name)`

A léptetésben:

* Kivonjuk a személy nevét (`name`) az elérési útból
* Betöltjük és konvertáljuk a képet `RGB`-be
* Lokalizáljuk az acokat a képen

Exportáljuk az arckódolásokat lemezre, hogy felhasználhatók legyenek az arcfelismerési szkriptünkben:

    `# Leirja az arci kodokat es neveket a lemezre `
    `print("[INFO] serializing encodings...")`
    `data = {"encodings": knownEncodings, "names": knownNames}`
    `f = open(args["encodings"], "wb")`
    `f.write(pickle.dumps(data))`
    `f.close()`

Az arc digitális lenyomatának létrehozásához nyisson meg egy terminált, és hajtsa végre a következő parancsot:

`$ python encode_faces.py --dataset dataset --encodings encodings.pickle \`
	`--detection-method hog`

A szkript futtatása után kapni fog egy pickle fájlt.



