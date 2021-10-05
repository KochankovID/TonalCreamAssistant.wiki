## Photo face recognition using opencv

Use Haar cascades for face detection (opencv/build/etc/haarcascades) 

`face_cascade_db = cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_frontalface_default.xml")`

Detect face

`face = face_cascade_db.detectMultiScale(img, 1.1, 19)`

Square face (Only for the demo)

`for (x,y,w,h) in face:`
	`cv2.rectangle(img, (x,y), (x+w,y+h), (0,255,0), 2)`

