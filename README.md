Augmented Reality with OpenCV (ORB Feature Detection)
Овој проект претставува Augmented Reality (AR) апликација развиена со Python и OpenCV.
Апликацијата користи feature detection и homography за да препознае таргет слика во реално време преку веб камера и да проектира видео врз детектираната површина.

Како функционира
Се користи ORB (Oriented FAST and Rotated BRIEF) алгоритам за детекција на keypoints.
Се врши feature matching помеѓу таргет сликата и webcam фрејмот користејќи BFMatcher.
Се применува Lowe’s ratio test за филтрирање на добри поклопувања.
Доколку има доволен број на matches:
Се пресметува Homography matrix (RANSAC).
Се врши Perspective Transform.
Се проектира видео врз детектираната површина.
Се користи masking техника за правилно overlay-ирање на видеото.

Технологии
Python
OpenCV
NumPy
ORB Feature Detection
Brute Force Matcher
Homography & Perspective Transformation
Real-time Video Processing

Потребни фајлови
target.jpeg → сликата што ќе се детектира
video.mov → видеото што ќе се проектира
Webcam

Како да го стартуваш
pip install opencv-python numpy
python main.py
Притисни Q за излез од апликацијата.

Што демонстрира проектот
Computer Vision концепти
Feature Detection & Matching
Real-time image processing
Геометриска трансформација (Homography)
Augmented Reality основи
