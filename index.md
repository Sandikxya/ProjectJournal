# The Mood Bracelet 

#### Student Name: Sandikshya Lamichhane
#### Student ID: 1139012
#### Course: DES222 Responsive Design and Technology
#### Assessment: Process Journal Task 2 and Task 3
#### Group Memebers: Jade Haua, Angelique Haynes, Sandikshya Lamichhane
#### Project Name: The Mood Bracelet

---

![Mood Bracelet concept sketch ](images/mood_bracelet.png)

---

# Table of Content
1. [Introduction](#introduction)
2. [Concept Development and Project Planning](#concept-development-and-project-planning)
3. [Features and Functionality](#features-and-functionality)
4. [Materials](#materials)
5. [Progress](#progress)
6. [Project Implementaion and Final Development](#project-implementation-and-final-development)
7. [Reflection](#refleection)
8. [Conclusion](#conclusion)
9. [Appendix: Techinal tools Used](#appendix-techinal-tools-used)

---

## Introduction:
The ***Mood Bracelet*** is a wearable device designed to reflect and share the user's emotional state in a simple and interactive way. Using a micro:bit, the bracelet tracks mood changes and displays them through lights and patterns. By touching the logo, users can see their current mood and interactions, making the bracelet both a personal mood tracer and an enjoyable tool for expressing emotions. 

---

## Concept Development and Project Planning:
In week 6 of DES222, we were introduced to project concepts and the process journal, which were required for Assessment 2 and 3. This week focused on concept development and learning how to document our progress effectively. We explored past student projects for inspiration, which helped us shape the idea for our own project: ***The Mood Bracelet***.

During this week, I spent time brainstorming different concepts and researching online. I ultimately decided to work on the Mood Bracelet, which was also mentioned by our tutor Toby as an example. I reached out to my previous teammates by email, and we agreed to form a group again for this project. Together, we communicated through Outlook emails, shared ideas, and decided to extend the bracelet’s functionality by adding features like measuring heart rate to meet the assessment requirements. We also sketched the initial design of the bracelet to visualize how it might look and function. 


We initially worked on our own for a while, then shared our slides and scripts through email so everyone could see the work and contribute together. We shared our thoughts using comments and implemented changes collaboratively. We also used several tools to develop our project ideas:
* *Paper sketches* to plan and design the Mood Bracelet.
* *PowerPoint* to create presentation slides.
* *Collaborative drafting* of the project script.
* *Microsoft MakeCode* to plan the code for heart rate monitoring and LED feedback.

---

## Features and Functionality:
The bracelet is designed to support emotional awareness with the following planned features:
* Heart rate monitoring using BBC micro:bit V2
* LED feedback to indicate emotional states ( Blue for "Calm" & Red for "Stressed")
* Mood Logging and summary mode.
* Manual mood input.
* Summary display activated by touching logo.

---
## Materials:

* BBC micro:bit V2
* Battery pack
* LED and conductive wires
* Soft fabric or wristband 
* Decorative chain / jwellery
* Tools: soldering iron, heat string, flame

---

## Progress:
* The primary code for heart rate monitoring, mood logging and LED feedback has been written. 
* Initial Sketches and LED animation designs have been completed. 
* Slides and Presentation script for Task 2 have been drafted collaboratively.
* Task 3 will focus on building the hands-on prototype and testing these planned features. 

---

## Future Improvement:
In the future, the bracelet could be enhanced with aditional features:
* Bluetooth syncing for mobile journaling.
* Haptic feedback for discreet alerts.
* Gesture-based input.
* Customizable mood colors and thresholds.
* Accessibility features such as audio or vibration cues. 

---

## Project Implementation and Final Development

* Week 9: Presentation and Planning

In week 9, our group presented our project concept *** The Mood Bracelet *** to the class. This was one of the first major steps in our project, and we wanted to make sure our idea was clear and acheivable before moving on to implementation. I was bit nervous but also excited to share our concept and hear what our tutor thought. We received useful feedback and suggestions that helped us improve the idea and plan for the next stage. After the presentation, we discussed what materials and components might be needed and began preparing for the implementation phase. During this time, we communicated through emails to share ideas and plan our next steps. I learned that planning and early feedback are crucial to avoid major problems later and to ensure that all team memabers have a clear understanding of the project goals.

![Initial LED coding](images/Initialcode.png)


* Week 10 - Break

It was our study break, so we didn't have aformal class. However, I used this time to review tutorials on pulse sensor integrationa nd lear more about how microcontrollers interpret heart rate data. Our group stayed in touch with eachother online to discuss about the project. 

This week I learned that research during breaks can make hands-on sessions smoother.

* Week 11 - ESP32 LED Testing

In Week 11, we focused on connecting the ESP32 to the LED strip and refining the code. We successfully programmed the LEDs to light up in a traffic light sequence - red to green - representing mood changes. It was really satisfying to see the lights respond as intended, as this was our first visible sign of progress.

Our lecturer, Toby, suggested integrating a pulse sensor to measure real BPM data instead of relying on pre-set or mock values. This would make the bracelet more functional and interactive. We began planning how to solder the ESP32, LED strip, and pulse sensor together in preparation for the wearable prototype. 

This week I learned about the importance of combining coding logic with hardware setup, even a small misconnection or coding mistake could prevent the LEDs from lighting correctly.

![ESP32 connected to LED strip showing red light](images/Red%20light.png)
![ESP32 connected to LED strip showing green light](images/Green%20light.png)

* Week 12 - Transition to Micro:bit 

In this week, we worked in the Engineering Project Laboratory to beign hands-on soldering and hardware setup. During that time, Toby suggested us to transitioned from ESP32 to BBC micro:bit V2, as it simplify coding and improve sensor compability, which was suitable for our demonstration. We spend our time soldeering the connections, attaching the sensor and testing the code on the micro:bit to read BPM data, but the reading were inconsistent and noisy. Despite our efforts to troubleshoot, we couldn't get the system to respond properly. We did work on the coding for the rest of the week but didn't get any success.

This week I learned how delicate pulse sensos can be, and that even small issues in wiring or grounding camn affect data accuracy. despite of that, working in the engineering lab also gave me hands-on experience using soldering equipment safely and precisely.

![Soldering](images/soldering.png)
![Using flame in heat string](images/Flame.png)

* Week 13 - Debugging

We continued troubleshooting the micro:bit and pulse sensor connection. And we realized we needed bit longer wires for our bracelet dsigned, so we asked Toby for the longer wires to allow more flexibility for the finger attachment. Me and Jade were soldering the new wires and connecting it to the micro:bit whereas Angie was working on fixing our code. 

After many attempts, we requested Toby to review the code, which was still giving unstable readings. He did tried different ways but still the data was very noisy and inconsitent. Since our coding didn't work again, we weren't able to build the prototype for our mood bracelet. So, even after adjustments, the results were too noisy for a stable otput, and we couldn't complete the full implementeation this week. Since, we were struggling with coding, Toby reassured us that it might be the pulse fault as well and he will get the new pulse and we can come to lab next week and finish our implementation. He even stated that he will try to crack the code and send us the code through. After couple of days, Toby send us the code that was giving stable data reading. 

This experience taught me how challenging sensor integration can be and how small hardware changes can affect readings. I also learned the importance of testing each change step-by-ste to identify where problems occur.

* Week 14 - Final Implementation and Design

This was the week Toby organised an extra lab session for our group to finalise the project. Using the updated code he shared by email, we tested the system again. Initially, the pulse reading were still noisy, so we replaced the pulse sensor, but problem continued. After further testing, we discovered that the one of the wire was bit loose. Once we fixed the wiring, the code finally started producing stable and accurate BPM readings.

With the pulse detection now working, we focused on the physical design of the Mood Bracelet. We attached the components neatly onto a soft wristband using a micro:bit holder and added a decorative chain on the wiring that was connected to the pulse sensor to enhance the look of the bracelet, using a hot glue gun. After assembling everything, we recorded an asthetic demonstration video, showing how the bracelet functioned and explaining its purpose for our final presentation. This week after we finish the video, we wrote a script us to say for our video.

This week was the most rewarding part of the project. This weeek, I learned how persistence and teamwork can overcome technical difficulties, and how much effort goes into building a working prototype from scratch. Seeing bracelet function properly after several weeks of testing and troubleshooting was a proud and memorable moment for us. 

![Final Code](images/Newcode.png)
![The Mood Bracelet Prototype](images/Mood%20Bracelet.png)

---

## Refleection

Working on the Mood bracelet project taught me valuable lessons about teamwork, problem-solving, and technical persistence. Once of the main challenges was stabilizing the pulse sensor readings, which rewuired repeated testing, wiring adjustments, and code refinement. Although frustating at times, it strengthend my patience and attention to detail. Working on lab helped us to gain practical experience with soldering and hardware setup while learning how hardware and softeare interact. With guidance from Toby, I learned the importance of collaborationa dn communication in overcoming technical issues. Overall, this project enhanced my ability to apply creative thinking to technical problems and manage time effectively under pressure.

---

## Conclusion

The Mood Bracelet project was a experience that combined creativity, technical problem-solving, and teamwork. Despite the challenges, we successfuly developed a functioning prototypr that reflected pulse readings through the micro:bit. Seeing the prototype functioning successfully and displaying consistent pulse reading was incredibly rewarding. Overall, the project strengthened the confidence in combining hardware with software, along with the ability to collaborate and communicate effectively in a team setting. 

---

## Appendix: Techinal tools Used

* Microcontroller: BBC micro:bit V2
* Sensor: Pulse Sensor for BPM reading
* Wiring: Conductive Wires
* Power: Battery Pack
* Tools: Soldering iron, heat string, flame, hot glue gun
* Software: Microsoft MakeCode
* Materials: Soft writband base, decorative chain

---










