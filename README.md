# Augmented Reality со OpenCV

Проект за реално време Augmented Reality (AR) користејќи Python и OpenCV.
Апликацијата детектира таргет слика преку веб камера и проектира видео врз детектираната површина користејќи feature matching и homography.
_________________________________________________________________
### 📸 Како функционира

Детекција на keypoints со ORB (Oriented FAST and Rotated BRIEF)
Споредување на features со Brute Force Matcher
Филтрирање на добри поклопувања со Lowe’s Ratio Test
Пресметка на Homography (RANSAC) за perspective transform
Проектирање на видео врз детектираната слика
Користење на маски за реалистично AR прикажување
_________________________________________________________________
### 🛠 Технологии

Python
OpenCV
NumPy
ORB Feature Detection
BFMatcher
Homography & Perspective Transform
Обработка на видео во реално време
_________________________________________________________________
### ▶️ Инсталација и стартување

1️⃣ Инсталирај dependencies
pip install opencv-python numpy
2️⃣ Стартувај ја апликацијата
python main.py
Притисни Q за да излезеш.
_________________________________________________________________
### 🎓 Што демонстрира проектот

Основи на Computer Vision
Feature detection & matching
Perspective transformation
Реално време AR имплементација
Маскирање и прикажување на слики
