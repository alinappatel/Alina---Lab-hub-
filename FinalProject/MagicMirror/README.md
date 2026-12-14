# Final Project - Interactive Affirmations Mirror

**Group Members** - Alina Patel (ap2599), Pallavi Srinivas (ps2269), Abiola Bolaji, (ab3394), Pallavi Khanna (pk633)

## Overview

We created a smart mirror that encourages users to practice self-care through three modes: Confident, Calm, and Stretch. In the ‘Confident’ mode, the mirror presents users with affirmations to recite out loud, advancing to the next affirmation only after the user repeats the current one. The ‘Calm’ mode guides users through box breathing exercises, while the ‘Stretch’ mode provides guided stretches.

Users can access these modes by performing different hand gestures in front of the mirror’s camera. To make the interactions more intuitive, we incorporated LED lights around the mirror’s frame to provide visual feedback. These lights flash or change colors in response to the user's gestures, indicating that the mirror has recognized their input and is transitioning to the next screen.

## Ideation

Prior to building anything or starting the design process, our first step was to identify the interactive device that we wanted to build. We came up with two potential options one was a smart mirror that provided users with affirmations and the other was an interactive coffee table:

**Interactive Coffee Table:** Coffee table with interactive features that promote socialization and community within large groups of people in a party setting

- **Problem:** Cliques form easily in party settings, with people gravitating towards those they may be familiar with and not expanding their circles and meeting new people
- **Approach:** Games prove to be fool proof way to foster connection and community between people and promote comfortability
- **Idea:** Coffee table that has games to bring in groups of people (who are using the table)

**Interactive Affirmations Mirror:**

- A smart mirror that has two modes: confident and calm.
- Interface: water lilies floating by the bottom of the mirror (tabletop arch mirror) that either begin to bloom (open) as the user moves through the interaction, or closes. There would be an LED outline on the outside of the mirror that gradually glows brighter or darker/into a different color depending on the mode.
  - **Mode 1: Confident**
    - The mirror displays one affirmation at a time and invites the user to say it aloud twice. Voice detection could register each repetition, with a touch or button option if voice sensing is unreliable.
    - As the user completes about 5–7 affirmations, the water lilies gradually open and the mirror’s warm pink or golden outline grows brighter.
    - At the end, the pond reaches its fullest bloom and the mirror gives a brief, encouraging message.
  - **Mode 2: Calm**
    - The mirror guides the user through a few slow breathing cycles, with a simple cue for when to inhale, hold, and exhale.
    - The user follows the cues at their own pace. As the session continues, the outline light gradually softens and dims from blueish-purple lights to no light, while the pond becomes still and the lilies gently close.
    - The scene can shift toward a quieter, nighttime look, with subtle stars or fireflies, then end with a gentle prompt to wind down or return to their day.
   
<img width="1242" height="2208" alt="IMG_8776" src="https://github.com/user-attachments/assets/88351c7d-4f01-4b3d-aaa4-1f6df4e163f4" 
/><img width="1242" height="2208" alt="IMG_8778" src="https://github.com/user-attachments/assets/57cc4f70-9ca9-4547-82a4-a225413ae320" />

After doing some research for both of these devices and concepts, we decided to go with the interactive affirmations mirror because the scope of this concept was more defined and it focused on one theme versus the interactive coffee table as it had multiple use cases. Given the time and resources we had, we decided that the interactive affirmations mirror was more feasible.

## Plan

In order to understand how to create the mirror and ensure that we built the final product by the deadline, we created a plan which states our timeline, how we plan to build the mirror, the materials needed, and a fall-back plan.

### If there is a team, who is on the team, what each person will work on.

- **Pallavi Khanna** - Hardware (building the mirror), helping out with storyboarding and UI and animations
- **Pallavi Srinivas** - storyboarding/UI design, visuals/animations using p5.js (generative art pieces as animations on interactive mirror), hardware
- **Alina Patel** - experience design, visuals/animations, hardware support
- **Abiola Bolaji** - hardware and physical engineering

### What is the big idea?

A smart mirror that has two modes: confident and calm.

Interface: water lilies floating by the bottom of the mirror (tabletop arch mirror) that either begin to bloom (open) as the user moves through the interaction, or closes. There would be an LED outline on the outside of the mirror that gradually glows brighter or darker/into a different color depending on the mode.

### 4. What is the project timeline?

| Task | Date |
| --- | --- |
| Experience Design/Visuals | November 30th |
| Hardware | December 5th |
| Iterative Testing | December 5th-10th |

### 5. What are the parts you need to acquire?

Two Way Mirror ~ https://www.amazon.com/gp/product/B01CZ35XWY/ref=o...

**Mirror and display:**

- 18 × 24-inch two-way mirror acrylic
- HDMI monitor - the 12 × 20-inch one may work; need to confirm its outer dimensions and that it fits behind the arch
- Micro-HDMI-to-HDMI cable - connects the Raspberry Pi 5 to the monitor

**Electronics and interaction:**

- Raspberry Pi 5
- MicroSD card, 32 GB or larger
- USB-C power supply for the Pi - Pi’s power separate from its HDMI connection
- About 2.5 meters of 5V addressable RGB LED strip, ideally around 30 LEDs per meter, to allow room to route it around the arch

### 6. What is your fall-back plan?

Interactive coffee table with a concrete musical interaction (streaming/music reactive LEDs/music visualizer)

Visualizer: https://editor.p5js.org/pallvisrinivas/sketches/MJa5ypkMr

## Design Process

### 1. Storyboarding

We created interaction storyboards to map out the user experience for each of the mirror's three modes. These helped us visualize how users would select a mode through hand gestures, interact with the on-screen instructions, and receive feedback through the animations and LED lights.

<img width="802" height="613" alt="storyboard confident" src="https://github.com/user-attachments/assets/b47b69d7-8200-4435-a9dd-7b619cf0a2f5" />
<img width="805" height="613" alt="storyboard stretch" src="https://github.com/user-attachments/assets/17066dfe-79c0-4f28-95eb-531819badab6" />
<img width="803" height="611" alt="storyboard calm" src="https://github.com/user-attachments/assets/4c4cd353-9135-430c-a1a5-36392f9fd474" />


### 2. Creating the Visuals

We agreed upon the visuals after discussing and hashing out the storyboard and knew that we were going for calming visuals that supported the feeling of guided meditation and self-help. Instead of creating key-frame animations for every possible state, we recognized that utilizing generative art would be the best way to develop interactive animation visuals that responded to a variety of different types of input.

As a team, we decided to utilize p5.js, a web-based generative art platform that enables us to make designs that are responsive to various different types of input. We leveraged Claude Code to help generate code to make our visualizations. The initial component we designed were the lotus visuals, as we wanted them to open and close when prompted. The lighting and colors used to depict the lotuses during different times of day and modes smoothly changed as the user went between modes. While the lotus visualization was perfected, the visualizations didn’t yet include the different modes that we aimed to include, notably Confident, Calm, Stretch.

We added modes for Confident and Calm to induce the user to repeat positive affirmations and practice mindful breathing. In the Confident mode, the mic on the device picks up on the audio the user is saying and checks if it matches the affirmation on the screen, only then does the next affirmation appear.

<img width="488" height="326" alt="p5js visuals" src="https://github.com/user-attachments/assets/9cc5604b-fde9-46bd-97d1-9a1b40c60060" />


Upon testing on the Pi and playing the visualizer on the monitor, we realized that we needed to rotate the visualization by 90 degrees to fill the entire screen; we tried altering the setting, but we found this method to be the easiest and most intuitive. We also tested by putting the mirror in front of it to get a feel for what the overall device looked and felt like from a user's perspective.

<img width="291" height="486" alt="testing pi" src="https://github.com/user-attachments/assets/319a873e-72d1-4a90-b4b6-f0efcf8bdf11" />

We noticed that although the visualizations looked nice on a normal computer screen and the monitor, it was far too dull to easily be seen through the two-way mirror. To improve this, we enhanced the colors in the visualization to make them even brighter and vibrant, as this will inevitably become duller once we construct the frame and add our two way mirror again.

<img width="477" height="466" alt="visuals 3" src="https://github.com/user-attachments/assets/9a271c4c-dca3-418f-9c09-afe084000798" />


### 3. Making the Pi interactive

### 4. Creating the Mirror Frame

As we were unable to find a frame without a glass pane that would hold the monitor as well as the mirror adequately, we decided to build the frame of the mirror. Our first step was to identify the different pieces we needed. To do that, we made a blueprint of how we wanted the frame to look like along with the dimensions of different pieces we needed.

<img width="437" height="329" alt="frame 1" src="https://github.com/user-attachments/assets/ca08a213-67df-49b5-bd3f-84ec80c59910" />
<img width="390" height="296" alt="frame 2" src="https://github.com/user-attachments/assets/afe226c4-6a93-475a-b5a6-92cffc1211c4" />


This image demonstrated how we wanted the mirror to be built. Our goal was to make the mirror resemble a vanity mirror and also be able to hide the monitor. In order to build the frame, we decided to use plywood and screws to hold different parts of the frame together.

To create the frame, we measured the monitor and the mirror which helped us determine the different pieces of wood we needed as shown above in the picture. This included pieces to create the edges of the mirror, hide the monitor, and hold the monitor in place.

<img width="312" height="419" alt="frame building 1" src="https://github.com/user-attachments/assets/e97159ac-ce94-4fb2-8e8c-ca0d170f8e09" />


For the edges of the mirror, we cut the plywood into four skinny trapezoids so they would fit and not overlap when we assembled the frame. The dimensions were:

- 20 x 2 inches for the height
- 26 x 2 inches for the width

To build the part that would hide the monitor, we cut the wood into four rectangles that had dimensions of:

- 19 x 2.5 inches for the height
- 24 x 2.5 inches for the width

Lastly, we cut three pieces of plywood to help hold the monitor in place behind the mirror. Their dimensions were 19 x 1 inches.

Once we cut all these pieces of wood we started to put the frame together.

<img width="498" height="373" alt="frame building 2" src="https://github.com/user-attachments/assets/11cd2f1a-331c-49d4-ad7a-ade1e2b6cc65" />


Since the three pieces we cut to hold the monitor ended up being too long, we found a metal piece which allowed us to attach the monitor to one of the three pieces which we attached to the frame.

<img width="565" height="375" alt="frame building 3" src="https://github.com/user-attachments/assets/ce5c0fff-2451-43c5-b7d5-198cfadf55b2" />

Once we built the frame, this is what the mirror looked like.

<img width="252" height="337" alt="frame building 4" src="https://github.com/user-attachments/assets/b64be711-fb76-4e27-9aec-ab8bf488a1ae" />

As a final touch, we also added LEDs. As stated above, the LEDs helped communicate to the user that the system received the user’s input. It also provided additional cues such as a progress bar for the stretching and guided breathing countdown.

<img width="322" height="434" alt="led 1" src="https://github.com/user-attachments/assets/16270249-b016-4785-bac6-bce911d6f73e" />

After putting everything together including the pi and visualizer, this was what the final product looked like.

<img width="306" height="409" alt="final design" src="https://github.com/user-attachments/assets/24f57942-65aa-4fa7-922a-08afb3c5e0b8" />

## Final Project Demonstration

https://github.com/user-attachments/assets/7f7c220b-23f4-4d47-8cc0-0f0874c753f9


## Individual Contributions

**Alina Patel (ap2599)** – Contributed to the initial concept, experience design, and visual direction of the interactive mirror. Developed the user flows, affirmation and breathing prompts, interaction feedback, and storyboards. Also contributed to planning the physical design and supported hardware integration.

**Pallavi Srinivas (ps2269)** – Contributed to storyboarding, UI design, and the development of the generative visuals and animations using p5.js. Worked on the visual transitions between modes and integrating the visual experience with the mirror's interactions.

**Pallavi Khanna (pk633)** – Focused on the physical design and construction of the mirror, including frame planning, measurements, and assembly. Also contributed to storyboarding, UI design, and visual development.

**Abiola Bolaji (ab3394)** – Focused on hardware and physical engineering, including the electronics, component integration, wiring, and assembly of the interactive mirror.
