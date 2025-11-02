[//]: # (# Vehicle Speed Detection)

[//]: # (### This repo is no longer maintained.)

[//]: # ()
[//]: # (![output.gif]&#40;output.gif&#41;)

[//]: # ()
[//]: # (Technologies used :)

[//]: # (- Python)

[//]: # (- opencv)

[//]: # (- dlib)

[//]: # (<br>)

[//]: # ()
[//]: # (Tasks breakdown)

[//]: # (1. Vehicle Detection)

[//]: # (    - We are using Haarcascade classifier to identify vehicles.)

[//]: # (2. Vehicle Tracking - &#40; assigning IDs to vehicles &#41;)

[//]: # (    - We have used corelation tracker from dlib library.)

[//]: # (3. Speed Calculation)

[//]: # (    - We are calculating the distance moved by the tracked vehicle )

[//]: # (		  in a second, in terms of pixels, so we need pixel per meter)

[//]: # (		  to calculate the distance travelled in meters.)

[//]: # (	- With distance travelled per second in meters, we will get the )

[//]: # (		  speed of the vehicle.)

[//]: # ()
[//]: # (#### How to run project? )

[//]: # ()
[//]: # (Follow steps:)

[//]: # ()
[//]: # (1. Clone repo :)

[//]: # (`git clone https://github.com/kraten/vehicle-speed-check`)

[//]: # ()
[//]: # (2. cd &#40;change directory&#41; into vehicle-speed-check)

[//]: # (`cd vehicle-speed-check`)

[//]: # ()
[//]: # (3. Create virtual environment)

[//]: # (`python -m venv venv`)

[//]: # ()
[//]: # (4. Activate virtual environment)

[//]: # (`./venv/bin/activate`)

[//]: # ()
[//]: # (5. Install requirements)

[//]: # (`pip install  -r requirements.txt`)

[//]: # ()
[//]: # (6. run speed_check.py script)

[//]: # (`python speed_check.py`)

[//]: # ()
[//]: # ()
[//]: # ()
[//]: # (#### Note: )

[//]: # ()
[//]: # (A lot of you were raising the same issue about code understanding. I know that I haven't properly commented out the code. So, here is the brief summary of what the code does and how-)

[//]: # ()
[//]: # (We have estimated these values manually for the current road to calculate pixels per metre&#40;ppm&#41;. Therefore, the value will vary from road to road and have to be adjusted to be used on any other video. )

[//]: # ()
[//]: # (If I talk about the part how we estimated ppm, we need to know the actual width in metres of the road&#40;you can use google to find the approximate width of the road in your country&#41;. Also, we have taken the video frame and calculated the width of the road in pixels digitally. Now, we have the width of the road in metres from the real world and in pixels from our video frame. To map the distances between these two worlds, we have calculated pixels per metre by dividing distance of road in pixels to metres.)

[//]: # ()
[//]: # (d_pixels gives the pixel distance travelled by the vehicle in one frame of our video processing. To estimate speed in any standard unit first, we need to convert d_pixels to d_metres.)

[//]: # ()
[//]: # (Now, we can calculate the speed&#40;speed = d_meters * fps * 3.6&#41;. d_meters is the distance travelled in one frame. We have already calculated the average fps during video processing. So, to get the speed in m/s, just &#40;d_metres * fps&#41; will do. We have multiplied that estimated speed with 3.6 to convert it into km/hr.)

[//]: # ()
[//]: # ()
[//]: # (### Pull requests are welcome)
# 🚗 Vehicle Speed Detection System  

A **real-time vehicle speed detection system** built using **Python**, **OpenCV**, and **Dlib**.  
This project detects vehicles from a video feed, tracks their movement, and calculates their approximate speed by analyzing pixel displacement across frames.  

---

## 📋 Overview  
The goal of this project is to **estimate vehicle speed** from video footage using computer vision techniques.  
It employs a **Haar Cascade Classifier** for vehicle detection and **correlation trackers** to maintain continuous tracking across frames.  
By measuring how far a vehicle travels in pixels over time and applying a scale factor, the program estimates real-world speed.  

---

## 🧠 Features  
- 🚘 Detects vehicles in video input using Haar Cascade Classifiers  
- 🎯 Tracks each vehicle with Dlib correlation trackers  
- ⚙️ Calculates real-world vehicle speed based on pixel displacement  
- 💾 Generates an output video with bounding boxes and detected speeds displayed  

---

## 🛠️ Tech Stack  
- **Language:** Python  
- **Libraries:** OpenCV, Dlib, NumPy  
- **Algorithm:** Haar Cascade Classifier for detection, Correlation Tracker for tracking  

---

##📈 Planned Future Improvements

Enhance speed estimation accuracy using camera calibration

Integrate license plate recognition (ANPR)

Add support for multiple lanes and vehicle classes

Bring out a new interface for the user

## 🚀 Getting Started  

### 1️⃣ Clone the repository  
```bash
git clone https://github.com/KaustubhSastry/Vehicle-speed-detection-system.git
cd Vehicle-speed-detection-system
pip install -r requirements.txt
python speed_check.py

