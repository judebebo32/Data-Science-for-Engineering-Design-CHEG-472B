# Test 1 — Build It, Measure It, Automate It

**When:** after Week 2 (announced in Week 2; build time ≈ 2 weeks; demo in class)\
**Format:** teams of 2–3 · **Grade:** 0 / 5 / 10 rubric (part of Tests, 10 %)\
**Hardware:** each team receives an **ELEGOO Smart Robot Car Kit V4.0**. You may instead (or additionally) use 3D-printed parts or another kit from the lists below.

## The challenge
Build a physical system, **collect data from its sensors**, and use that data (with Python in Colab) to **design an automated behaviour**. The behaviour can be a rule you tuned from data, a regression or classifier you trained, or a model that runs on a phone or PC and sends commands. The point is not the fanciest robot. It is to close the loop **sense → log data → analyse in Python → decide → act → measure performance**.

## Five project options (pick one, or propose your own)

### Option 1 · Data-tuned line follower (Elegoo car)
- **Build:** the stock car with its 3-channel line-tracking module.
- **Data:** log the IR readings (left, middle, right) and your manual steering command while you drive the car around a taped track by remote or app. Aim for at least 500 samples.
- **Model:** in Colab, train a **decision tree classifier** (sensor readings → left/straight/right). Export the tree's rules as `if/else` code for the Arduino sketch.
- **Automate and measure:** lap time and the number of line departures for the hand-written rules vs. your learned rules, over 5 laps each.

### Option 2 · Safe-stopping obstacle avoidance (Elegoo car)
- **Build:** the car with its ultrasonic sensor (and servo).
- **Data:** at several motor PWM speeds, drive at a wall and log the ultrasonic distance vs. time. Measure the stopping distance with a tape measure.
- **Model:** fit a **regression** of stopping distance vs. speed (and battery voltage if you can log it). Use it to set a speed-dependent braking threshold.
- **Automate and measure:** the collision rate and closest approach, fixed threshold vs. your model-based threshold, over 20 runs. Include the uncertainty in the sensor readings.

### Option 3 · Phone-controlled car with MIT App Inventor (+ tilt or voice control)
*Builds directly on your [Individual Project 1 App Inventor app](../projects/individual-project-1-app-inventor.md): the same sensor and Clock blocks, now sending commands to the car instead of saving them.*
- **Build:** the car plus a phone app made in [MIT App Inventor](https://appinventor.mit.edu/) that talks to the car over Bluetooth or Wi-Fi. (The V4.0 includes a Wi-Fi camera module and the ELEGOO app protocol; alternatively add an HC-05/HC-06 Bluetooth module.)
- **Data:** use the phone's **accelerometer**. Record tilt angles while users try to drive.
- **Model:** choose the tilt **dead-zone and gain** from the data (or train a small classifier for gestures), so that driving is smooth and unintended moves are rare.
- **Automate and measure:** time to complete a slalom with button control vs. tilt control, across 3 users.

### Option 4 · Vision-based traffic-sign driving (camera + Teachable Machine)
- **Build:** the car's ESP32 camera, or a phone mounted on a 3D-printed holder, streaming images.
- **Data:** collect at least 100 images each of 3–4 printed signs (stop, left, right, nothing).
- **Model:** train an image classifier with [Google Teachable Machine](https://teachablemachine.withgoogle.com/) or in Colab. Run it on a laptop or phone and send commands to the car.
- **Automate and measure:** the classification confusion matrix on a held-out set, and the success rate of completing a sign course. Discuss lighting bias.

### Option 5 · Smart greenhouse / plant-watering controller (non-car option)
- **Build:** an Arduino (e.g., the ELEGOO UNO R3 starter kit) + a soil-moisture sensor + a temperature/humidity sensor (DHT11) + a small pump or relay.
- **Data:** log moisture, temperature and humidity every minute for several days, including watering events.
- **Model:** fit the drying rate (regression) as a function of temperature and humidity, and **predict** when moisture will cross the dry threshold.
- **Automate and measure:** a controller that waters **before** the threshold is reached, vs. simple on/off control. Compare the time spent too dry and the water used.

> **Your own idea?** A self-balancing robot, a sun-tracking solar panel, a smart fan, a conveyor sorter by colour… Get it approved by the instructor in Week 2.

## Parts and build options

**Kit documentation and code**
- ELEGOO Smart Robot Car Kit V4.0: [tutorials, code and app downloads](https://www.elegoo.com/blogs/arduino-projects/elegoo-smart-robot-car-kit-v4-0-tutorial) · [ELEGOO's GitHub code repository](https://github.com/elegooofficial/ELEGOO-Smart-Robot-Car-Kit-V4.0)
- [MIT App Inventor](https://appinventor.mit.edu/) · source: [mit-cml/appinventor-sources](https://github.com/mit-cml/appinventor-sources)
- [Google Teachable Machine](https://teachablemachine.withgoogle.com/) · [community repo with examples](https://github.com/googlecreativelab/teachablemachine-community)
- ESP32 camera driver: [espressif/esp32-camera](https://github.com/espressif/esp32-camera)
- TinyML on microcontrollers (advanced): [Edge Impulse](https://edgeimpulse.com/) · [Arduino Nano 33 BLE Sense firmware](https://github.com/edgeimpulse/firmware-arduino-nano-33-ble-sense)

**3D-printed options** (Bucknell makerspace / any FDM printer)
- Robot car chassis and sensor mounts: [Printables search: robot car chassis](https://www.printables.com/search/models?q=robot%20car%20chassis) · [Thingiverse search: Arduino robot car](https://www.thingiverse.com/search?q=arduino+robot+car&type=things)
- Elegoo V4 add-ons (phone holder, bumpers, sensor brackets): [Thingiverse search: Elegoo smart car](https://www.thingiverse.com/search?q=elegoo+smart+robot+car&type=things)
- Fully 3D-printed open-source robots: [Otto DIY](https://www.ottodiy.com/) (biped robot, App Inventor-friendly) · [Printables search: line follower](https://www.printables.com/search/models?q=line%20follower)
- Phone mount for vision projects: [Printables search: phone holder robot](https://www.printables.com/search/models?q=phone%20holder%20robot)

**Other kits** (Amazon search links; prices change, so compare reviews and check with the instructor before buying)
- [ELEGOO Smart Robot Car Kit V4.0](https://www.amazon.com/s?k=ELEGOO+Smart+Robot+Car+Kit+V4.0)
- [ELEGOO UNO R3 Super Starter Kit](https://www.amazon.com/s?k=ELEGOO+UNO+R3+Super+Starter+Kit) (for Option 5)
- [Arduino automatic plant-watering kit](https://www.amazon.com/s?k=arduino+automatic+plant+watering+kit+soil+moisture+sensor+pump)
- [Freenove 4WD car kit for Raspberry Pi Pico W](https://www.amazon.com/s?k=Freenove+4WD+Car+Kit+Raspberry+Pi+Pico) (MicroPython)
- [ESP32-CAM development board](https://www.amazon.com/s?k=ESP32-CAM+development+board)
- [HC-05 Bluetooth module](https://www.amazon.com/s?k=HC-05+bluetooth+module+arduino)
- [Arduino Nano 33 BLE Sense / Tiny Machine Learning Kit](https://www.amazon.com/s?k=Arduino+Tiny+Machine+Learning+Kit)
- [Sun-tracking solar panel kit](https://www.amazon.com/s?k=arduino+solar+tracker+kit)

## Deliverables
1. **Demo (in class, 5 min):** show the automated behaviour working, **and failing**: show where it breaks.
2. **Colab notebook:** raw data logs (CSV), cleaning, plots, the model/rule derivation, and the performance comparison (before vs. after automation, with repeated trials and the spread).
3. **2-page design brief (written by you):** inputs, design variables, constraints and objective; how the data shaped the design; results with uncertainty; limitations and safety considerations.
4. **Code:** the Arduino sketch or app (an `.aia` file or screenshots of the blocks), in a GitHub repo or zipped.
5. **AI Engineering Log** and a 1-paragraph **individual contribution statement** per member.

## Safety
LiPo/Li-ion batteries: never leave them charging unattended; disconnect when not in use. Keep water (Option 5) away from electronics; use a relay module rated for your pump. No modification of mains-voltage devices.

### Grading (0 / 5 / 10)
| Score | Meaning |
|---|---|
| **10 — Excellent** | Accurate and complete; deep understanding; creative approach; clear, error-free presentation with useful, labelled figures; tools used effectively |
| **5 — Satisfactory** | Mostly complete and partly accurate; basic understanding; standard methods; organised but with minor errors or unclear figures |
| **0 — Needs improvement** | Inaccurate or incomplete; little understanding; poorly organised or confusing; tools not used effectively |

**What earns a 10:** the behaviour is genuinely derived from your data (not just hand-tuned); performance is measured with repeated trials and the spread is shown; the limitations are honest; the code and data are reproducible.

## 🎥 Helpful videos
| Video | Channel | Length |
|---|---|---|
| [How to play with ELEGOO Smart Robot Car V4.0 with Camera](https://www.youtube.com/watch?v=1msnPf8uimU) | Elegoo Official | 4:17 |
| [Elegoo Smart Robot Car V4.0: Beginner's Guide to Setup and Arduino Programming](https://www.youtube.com/watch?v=fRZVUV4VT4w) | IT Samurai Teacher | 1:04:21 |
| [Bluetooth controlled Robot using Arduino Uno and MIT App Inventor](https://www.youtube.com/watch?v=QC6TDIduhfg) | Srishti Robotics | 14:39 |
| [How I Built a Line Follower Robot using Arduino + IR Sensors](https://www.youtube.com/watch?v=BjpnhSLiP4U) | Lee Curiosity | 6:54 |
| [Arduino Obstacle Avoiding Robot – Full Step-by-Step Tutorial](https://www.youtube.com/watch?v=i__QrLiV8xE) | Mahade DIY | 15:45 |
| [Teachable Machine Tutorial 1: Gather](https://www.youtube.com/watch?v=DFBbSTvtpy4) | Experiments with Google | 2:16 |
| [ESP32-CAM: Simple AI Robot (Object Detection, Tracking, Lane Tracking)](https://www.youtube.com/watch?v=4C2c0xs6eFg) | Robotics Learner | 4:35 |
| [What Is Edge Impulse and tinyML?](https://www.youtube.com/watch?v=_1Pl6TmJugE) | Edge Impulse | 4:58 |
