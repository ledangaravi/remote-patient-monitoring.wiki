The source code for the Android app can be found using this [link](https://github.com/ledangaravi/remote-patient-monitoring/tree/master/Smartphone%20Apps/Android/Patient24). The bluetooth low energy functionality of the app is based on the source code of the app [nRF Toolbox](https://github.com/NordicSemiconductor/Android-nRF-Toolbox). This was done to reduce development time and ensure compatibility with the bluetooth chip used on the wearable which, like the app, is produced by NordicSemiconductor. 

The java classes used in the implementation of the app can be broadly split into two categories:
* #### [User Interface Components](#user-interface-components)
* #### [Wireless Communication Components](#wireless-communication-components)

The user interface components control the layout, appearance, and responses to user input. The communication classes handle the Bluetooth, NFC, and SMS functionality of the app. 
 
## User Interface Components
### Main Activity - _[MainActivity.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/MainActivity.java)_
This activity is launched upon opening the app. 

It contains all the global visual elements. In particular, it controls the app bar and the navigation drawer. When a user selects an item in the navigation drawer, the function _onNavigationItemSelected()_ is called and creates an inflates an instance of the selected fragment. 

The MainActivity class also starts the Bluetooth Service in response to the user clicking the "CONNECT" button in the App Bar. This is defined in the _onConnectClicked()_ function. 

Communication between the main activity and the fragments varies between the fragments. 

#### Communication with Bluetooth Service
Once the Bluetooth Service is running in the background, the MainActivity receives Bluetooth data using the Broadcast Receiver _mBroadcastReceiver_.

#### Communication with the Live Dashboard Fragment
The Bluetooth data is passed from the MainActivity to the Live Dashboard Fragment by writing the data to a view model named _mViewModel_ defined in the _LiveDataViewModel_ class. The Live Dashboard Fragment uses this view model to populate the appropriate UI fields.

#### Communication with NFC Intents
When an intent is received by the MainActivity, the function _onNewIntent()_ is called. If the intent was sent by an NFC event, as defined in the _AndroidManifest.xml_, the device name is read from the intent and the function _start_NFC_BLE_Scan()_ is called. This function launches the Bluetooth scanner in the background and connects to the device with the provided name, if it is found. 

### Live Dashboard - _[LiveDashboardFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/LiveDashboardFragment.java)_

For graphing purposes the popular [GraphView library](https://github.com/jjoe64/GraphView) by github user jjoe64 was adapted for use as a real-time graph.

### Quiet Mode -  _[patientViewFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/patientViewFragment.java)_

The [custom-analog-clock-view library](https://github.com/rosenpin/custom-analog-clock-view) by github user rosenpin was used. 

### Settings - _[SettingsFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/SettingsFragment.java)_

### About - _[AboutFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/AboutFragment.java)_

The [android-about-page library](https://github.com/medyo/android-about-page) by github user medyo was used.


## Wireless Communication Components
### Bluetooth Low Energy Service - _[BluetoothService.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/bluetooth/BluetoothService.java)_

### NFC

### SMS Service
