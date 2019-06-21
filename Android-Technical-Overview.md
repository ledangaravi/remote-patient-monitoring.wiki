The source code for the Android app can be found using this [link](https://github.com/ledangaravi/remote-patient-monitoring/tree/master/Smartphone%20Apps/Android/Patient24). The bluetooth low energy functionality of the app is based on the source code of the app [nRF Toolbox](https://github.com/NordicSemiconductor/Android-nRF-Toolbox). This was done to reduce development time and ensure compatibility with the bluetooth chip used on the wearable which, like the app, is produced by NordicSemiconductor. 

Android applications are made up of four primary components: 
1. Fragments & Activities
* MainActivity.java
* LiveDashboardFragment.java
* patientViewFragment.java
* SettingsFragment.java
* AboutFragment.java
2. Services

3. Broadcast Receivers
4. Content Providers
 
## UI Components
### Main Activity - _[MainActivity.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/MainActivity.java)_

#### Communication with the Live Dashboard Fragment

#### Communication with Bluetooth Service

#### Communication with NFC Intents

### Live Dashboard - _[LiveDashboardFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/LiveDashboardFragment.java)_

For graphing purposes the popular [GraphView library](https://github.com/jjoe64/GraphView) by github user jjoe64 was adapted for use as a real-time graph.

### Quiet Mode -  _[patientViewFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/patientViewFragment.java)_

The [custom-analog-clock-view library](https://github.com/rosenpin/custom-analog-clock-view) by github user rosenpin was used. 

### Settings - _[SettingsFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/SettingsFragment.java)_

### About - _[AboutFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/AboutFragment.java)_

The [android-about-page library](https://github.com/medyo/android-about-page) by github user medyo was used.


## Communication
### Bluetooth Low Energy Service - _[BluetoothService.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/bluetooth/BluetoothService.java)_

### NFC

### SMS Service
