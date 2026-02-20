# Augmented Reality со OpenCV

Проект за реално време Augmented Reality (AR) користејќи Python и OpenCV.
Апликацијата детектира таргет слика преку веб камера и проектира видео врз детектираната површина користејќи feature matching и homography.
_________________________________________________________________
### 📸 Како функционира

Детекција на keypoints со ORB (Oriented FAST and Rotated BRIEF) <br>
Споредување на features со Brute Force Matcher <br>
Филтрирање на добри поклопувања со Lowe’s Ratio Test <br>
Пресметка на Homography (RANSAC) за perspective transform <br>
Проектирање на видео врз детектираната слика <br>
Користење на маски за реалистично AR прикажување <br>
_________________________________________________________________
### 🛠 Технологии

Python <br>
OpenCV <br>
NumPy <br>
ORB Feature Detection <br>
BFMatcher <br>
Homography & Perspective Transform <br>
Обработка на видео во реално време <br>
_________________________________________________________________
### ▶️ Инсталација и стартување

1️⃣ Инсталирај dependencies <br>
pip install opencv-python numpy <br>
2️⃣ Стартувај ја апликацијата <br>
python main.py <br>
Притисни Q за да излезеш. <br>
_________________________________________________________________
### 🎓 Што демонстрира проектот

Основи на Computer Vision <br>
Feature detection & matching <br>
Perspective transformation <br>
Реално време AR имплементација <br>
Маскирање и прикажување на слики <br>
