To maximise the market that the Patient24 solution addresses, it was decided to produce both and Android and an iOS app. The apps were developed in parallel to ensure consistency in functionality as well as the look and feel of the applications. The primary goal of the apps was to act as a base-station for the wearable while being extremely simple to use by the patient and/or carer. 

The apps were implemented in four distinct sprints. 

### 1. Implementing Bluetooth Low Energy Functionality
The starting point for this app was the implementation of Bluetooth Low Energy (BLE) as this was the most essential function of the app, connecting to the device and receiving data. Therefore, using various resources including Apple’s official documentations of BLE as well as a tutorial on creating BLE iOS application from scratch, the first prototype of the app was created. It was simple one-page app that displayed certain measurements such as heart rate when connected to a heart rate monitor. Despite it’s simple user interface, the backend for BLE was established and could be easily modified to add more services and connect to more devices.

### 2. Designing and implementing the GUI
Moving on, the next step was to have a proper, professional looking graphical user interface (GUI) for navigating the app. It was also necessary the both the Android and iOS apps have similar if not identical GUIs. The solution to that was using Google’s Material Design which provided templates and classes for both iOS and Android. Hence, by building on a template for a shopping app called “Shrine”, a new GUI was designed and created for both apps that included expanding cards to show measurements as well as Google-style theme and menu buttons.

At this point, the features of both designs stated above were combined to create one app that had the Google Material Design’s GUI and the BLE backend. This task proved to be difficult at times due to the fact that the Material Design classes that were used interacted slightly differently to native iOS swift classes.

### 3. Adding Functionality
Having made an app that performs the necessary functions and has a competent GUI, the next step was to finalize the app by adding extra features and functions. These included pages such as “Settings”, “Alert History”, “Quiet Mode”, “About” and a menu for navigating between the pages. All the pages mentioned required new classes and had to be configured to have the same theme and design. 

### 4. Refining Design Elements
Finally, the colour scheme was decided to be based on Imperial College London’s colours, a designated Bluetooth button was implemented as well as SOS text messages and contact emails.