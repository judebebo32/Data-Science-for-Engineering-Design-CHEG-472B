# Individual Project 1 — Build a Data-Collecting App with MIT App Inventor

**Assigned:** Week 1 · **Checkpoint:** a working app and your CSV, before the Week 2 class · **Final due:** end of Week 2 (before the Week 3 class)\
**Work:** individual · **Weight:** Individual Project 1 of 2 (Individual Projects are 20 % of the grade) · **Rubric:** 0 / 5 / 10\
**Tools:** [MIT App Inventor](https://ai2.appinventor.mit.edu/) (free, in the browser), the MIT App Inventor Companion app on an Android or iOS phone, and Google Colab. No coding experience is needed to start.

## Goal
Design and build a **simple phone app that measures something about an engineering system and saves the readings as a CSV file**. You are acting as both the engineer who defines the problem and the person who builds the data-collection tool. In Week 2 you then analyse your own data in Python.

## How this fits the course
This is deliberately the first step of a thread that runs through the semester:

| When | What you do with this app and its data |
|---|---|
| **Week 1** (now) | Frame a problem with **inputs, design variables, constraints, objectives and outputs**, then build a tool that collects **experimental data** for it |
| **Week 2** | Load **your own CSV** in the Colab notebook ([Part 6](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/01_Getting_Started_with_Python_in_Colab.ipynb)), finish the project analysis, and reuse one number as the **data touch** in [HW 1](../homework/hw-01-python-for-engineering.md) |
| **Weeks 3–4** | Quantify the noise and uncertainty in your own measurements (mean, standard deviation, sampling-interval jitter) |
| **Test 1** | Reuse the same App Inventor skills for **Option 3**, the phone-controlled car, in [Test 1](../assessments/test-1-build-and-automate.md) |

## Choose ONE design brief
| # | Brief | Phone sensor | What you measure | Physics check (what you expect) |
|---|---|---|---|---|
| A | **Machine vibration logger**: put the phone on a running washing machine, a desk fan or a 3D printer | AccelerometerSensor | x, y, z acceleration every 0.2 s | At rest the magnitude should be about 9.81 m/s²; running machines add a periodic signal |
| B | **Ramp slope checker**: measure accessible ramps around campus | OrientationSensor | Pitch angle at 5–10 points per ramp | U.S. accessibility guidance limits ramp slope to 1:12, about 4.8° |
| C | **Light-level logger**: lab bench, study room or dorm lighting over a day | LightSensor (Android only) | Illuminance (lux) once per second | Desk work is usually lit at a few hundred lux; light falls off with distance from the source |
| D | **Walking or commute logger** | Pedometer or LocationSensor | Steps or position and speed every few seconds | Typical walking speed is about 1.2–1.4 m/s |
| E | **Lab data-entry app** (works with **no sensors** and on the emulator) | None: a text box plus the Clock | A reading you type in, e.g. the temperature of a cooling cup of coffee from a kitchen thermometer every minute | Newton's law of cooling: the temperature falls exponentially towards room temperature |
| F | **Your own idea** | Any | (approve it with the instructor) | State your own expected result |

> **Privacy and safety:** location data is personal, so for Brief D do not share raw coordinates publicly. Use a route you are comfortable sharing, or keep only speed and distance. Secure the phone before putting it on any machine, and never on moving parts.

## Step 1 · Set up (15 min)
1. Go to [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu/) and sign in with a Google account.
2. Install the **MIT App Inventor Companion** on your phone ([setup guide](https://appinventor.mit.edu/explore/ai2/setup)). No phone? Use the [emulator](https://appinventor.mit.edu/explore/ai2/setup-emulator) and choose Brief E.
3. Start a new project named `Project1_LastName`, then connect your phone with **Connect → AI Companion** and scan the QR code ([Wi-Fi connection guide](https://appinventor.mit.edu/explore/ai2/setup-device-wifi.html)).

## Step 2 · Build the app (worked example for Brief A)
For the other briefs, swap the sensor and the values you save.

**Designer** (drag these onto Screen1):
| Component | Name | Settings |
|---|---|---|
| Button | `StartButton` | Text: "Start logging" |
| Button | `StopButton` | Text: "Stop" |
| Button | `ShareButton` | Text: "Share CSV" |
| Label | `StatusLabel` | Text: "Ready" |
| AccelerometerSensor (Sensors drawer) | `AccelerometerSensor1` | Enabled ✔ |
| Clock (Sensors drawer) | `Clock1` | TimerInterval **200** (ms); TimerEnabled **unchecked**; TimerAlwaysFires ✔ |
| File (Storage drawer) | `File1` | Leave the defaults |
| Sharing (Social drawer) | `Sharing1` | |

**Blocks:**
1. Create two global variables: `rows` = 0 and `savedPath` = "" (empty text).
2. **when StartButton.Click:** call `File1.SaveFile` with text `time_ms,ax,ay,az` followed by a new line (`\n`) and fileName `data.csv`. This writes the header row. Then set `global rows` to 0 and set `Clock1.TimerEnabled` to **true**.
3. **when Clock1.Timer:** call `File1.AppendToFile` with fileName `data.csv` and, as text, a **join** of `Clock1.SystemTime`, ",", `AccelerometerSensor1.XAccel`, ",", `YAccel`, ",", `ZAccel` and `\n`. Then add 1 to `global rows` and set `StatusLabel.Text` to "Rows: " joined with `global rows`.
4. **when StopButton.Click:** set `Clock1.TimerEnabled` to **false**.
5. **when File1.AfterFileSaved (fileName):** set `global savedPath` to `fileName`. This event fires after every save, so it always holds the file's full location.
6. **when ShareButton.Click:** call `Sharing1.ShareFile` with `global savedPath`, then email the file to yourself or save it to Google Drive.

> A file name **without** a leading slash, such as `data.csv`, is written to the app's private folder, which is why you need the Sharing button to get it off the phone. See the File component in the [Storage reference](https://ai2.appinventor.mit.edu/reference/components/storage.html).

**Hints for the other briefs:** B uses `OrientationSensor1.Pitch` (save a row on a button press instead of a timer, and add a text box for the location name). C uses `LightSensor1.Lux` with TimerInterval 1000. D uses `Pedometer1.WalkSteps` or `LocationSensor1.Latitude`, `Longitude` and `Speed`. E uses a `TextBox` plus a "Save reading" button that appends `Clock1.SystemTime`, the typed value and a new line. Component details are in the [Sensors reference](https://ai2.appinventor.mit.edu/reference/components/sensors.html).

## Step 3 · Collect data
- Briefs A, C, D: at least **100 rows** under at least **two conditions** you choose to compare (for example, the fan on low vs. high, the lamp on vs. off, walking vs. climbing stairs).
- Briefs B and E: at least **20 rows** (B: at least 3 ramps; E: at least 20 minutes of cooling).
- Write down anything that might affect the data: where the phone was, its orientation, interruptions.

## Step 4 · Checkpoint: take a first look (before the Week 2 class, no Python yet)
Open the CSV in Google Sheets or Excel and record:
1. the number of rows, and the time span covered
2. the **actual** sampling interval: the average difference between consecutive `time_ms` values. Is it really 200 ms?
3. one chart, with axis labels and units
4. whether the data matches your **physics check** from the brief table. If not, why not?

## Step 5 · Analyse it in Python (Week 2)
Open the Week 2 notebook, upload your CSV and complete **Part 6 (Exercise 2.8)** with your own data:
1. Convert the timestamps to seconds and compute the quantity you care about (for example, the acceleration magnitude).
2. Label each row with its **condition** and compare the conditions with `groupby` (mean and standard deviation).
3. Check the real sampling interval with a histogram, and explain any gaps.
4. Make at least **two** labelled figures (with units) and write one-sentence takeaways.
5. Compare the result with your **physics check** and explain any disagreement (sensor noise, placement, sampling rate).

## What to submit (on Moodle)
1. **Your app:** export the project in App Inventor via **Projects → Export selected project (.aia)**.
**Checkpoint (before the Week 2 class):** the `.aia` export, the CSV and your Step 4 notes.

**Final (end of Week 2):**
2. **Your data:** the CSV file.
3. **Your Colab notebook** (`.ipynb` and a PDF export) with the Step 5 analysis. It must run top to bottom after **Runtime → Restart session and run all**.
4. **A two-page project report** (PDF), written by you:
   - **User and need:** who would use this, and what decision would the data support?
   - **Problem framing:** the inputs, design variables, constraints, objectives/metrics and outputs (the Week 1 framework)
   - **Data type:** experimental or operational? What are its limitations (sensor quality, sampling rate, placement)?
   - **Screenshots** of your Designer and Blocks screens, plus the Step 4 chart
   - **Results:** your Step 4 and Step 5 findings, with the two figures and the physics check
   - **One improvement:** what you would change in version 2 of the app

## Grading (0 / 5 / 10)
| Score | Meaning |
|---|---|
| 10 | The app works and exports a clean CSV with a header; the data meets the size and condition requirements; the notebook runs and compares the conditions with clear, labelled figures; the report frames the problem with all five Week 1 elements and discusses the physics check honestly |
| 5 | The app mostly works, but the data is thin or from one condition only; the analysis or framing is incomplete; figures lack units or takeaways |
| 0 | No working app or no data; the notebook does not run; the report is missing or does not address the problem |

### AI Engineering Log (required)
Add this table at the end of every submission. *"I did not use AI for this assignment"* is an acceptable entry.

| Step | What to write |
|---|---|
| **ASK** | The exact prompt(s) you gave the AI tool |
| **USE** | Which parts of the output you used, and where |
| **VERIFY** | How you checked it: a hand calculation, a known test case, units, a plot |
| **CORRECT** | What was wrong, missing or inefficient, and how you fixed it |
| **REFLECT** | What you understand now that the AI did not do for you |

> Generative AI **may** be used to debug, generate code and brainstorm. It **may not** be used to write your explanations, reports or reflections.

## Help and videos
| Video | Channel | Length |
|---|---|---|
| [Getting Started with App Inventor (October 2026 Version)](https://www.youtube.com/watch?v=uOC58_ZCbiU) | MIT App Inventor | 11:52 |
| [Talk To Me (part 1), MIT App Inventor Tutorial #1](https://www.youtube.com/watch?v=Vdo8UdkgDD8) | MIT App Inventor | 6:47 |
| [How To Use Accelerometer Sensor in MIT App Inventor 2](https://www.youtube.com/watch?v=oeipDgYaFoo) | The Coding Bus | 4:40 |
| [How to use Clock in MIT App Inventor (Clock/Timer Component)](https://www.youtube.com/watch?v=zVcwG4STCso) | The Coding Bus | 4:59 |

- [Setting up App Inventor](https://appinventor.mit.edu/explore/ai2/setup) · [Sensors reference](https://ai2.appinventor.mit.edu/reference/components/sensors.html) · [Storage (File) reference](https://ai2.appinventor.mit.edu/reference/components/storage.html) · [Social (Sharing) reference](https://ai2.appinventor.mit.edu/reference/components/social.html)
- Stuck? Ask in office hours, or post a screenshot of your blocks in the course forum.
