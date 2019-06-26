The source code for the Android app can be found using this [link](https://github.com/ledangaravi/remote-patient-monitoring/tree/master/Smartphone%20Apps/Android/Patient24). The bluetooth low energy functionality of the app is based on the source code of the app [nRF Toolbox](https://github.com/NordicSemiconductor/Android-nRF-Toolbox). This was done to reduce development time and ensure compatibility with the bluetooth chip used on the wearable which, like the app, is produced by NordicSemiconductor. 

The java classes used in the implementation of the app can be broadly split into two categories:
* #### [User Interface Components](#user-interface-components)
    * [Main Activity](main-activity-\--mainactivityjava)
         * [Communication with Bluetooth Service](#communication-with-bluetooth-service)
         * [Communication with the Live Dashboard Fragment](#communication-with-the-live-dashboard-fragment)
         * [Communication with NFC Intents](#communication-with-nfc-intents)
    * [Live Dashboard](live-dashboard---livedashboardfragmentjava)
    * [Quiet Mode](#quiet-mode----patientviewfragmentjava)
    * [Alert History](#alert-history----historyfragmentjava)
    * [Settings](#settings---settingsfragmentjava) 
    * [About](#about---aboutfragmentjava) 
* #### [Wireless Communication Components](#wireless-communication-components)
    * [Bluetooth Low Energy Service](#bluetooth-low-energy-service---bluetoothservicejava)
    * [NFC](#NFC)
    * [SMS](#SMS)

The user interface components control the layout, appearance, and responses to user input. The communication classes handle the Bluetooth, NFC, and SMS functionality of the app. 
 
# User Interface Components
## Main Activity - _[MainActivity.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/MainActivity.java)_
This activity is launched upon opening the app. 

It contains all the global visual elements. In particular, it controls the app bar and the navigation drawer. When a user selects an item in the navigation drawer, the function _onNavigationItemSelected()_ is called and creates an inflates an instance of the selected fragment. 

The MainActivity class also starts the Bluetooth Service in response to the user clicking the "CONNECT" button in the App Bar. This is defined in the _onConnectClicked()_ function. 

Communication between the main activity and the fragments varies between the fragments: 

### Communication with Bluetooth Service
Once the Bluetooth Service is running in the background, the MainActivity receives Bluetooth data using the Broadcast Receiver _mBroadcastReceiver_.

### Communication with the Live Dashboard Fragment
The Bluetooth data is passed from the MainActivity to the Live Dashboard Fragment by writing the data to a view model named _mViewModel_ defined in the _LiveDataViewModel_ class. The Live Dashboard Fragment uses this view model to populate the appropriate UI fields.

### Communication with NFC Intents
When an intent is received by the MainActivity, the function _onNewIntent()_ is called. If the intent was sent by an NFC event, as defined in the _AndroidManifest.xml_, the device name is read from the intent and the function _start_NFC_BLE_Scan()_ is called. This function launches the Bluetooth scanner in the background and connects to the device with the provided name, if it is found. 

## Live Dashboard - _[LiveDashboardFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/LiveDashboardFragment.java)_

The Live Dashboard contains a displays a list of cards that contain information about each sensor and displays their live data. This list is made to be dynamic using a RecyclerView framework:

On creating the fragment, a custom RecyclerView object defined in the _LiveDashboardCardAdapter.java_ class is instantiated. 
Additionally, an observer is defined which monitors changes in the LiveData object that contains the most recent sensor data. When the data in the object changed the function _notifyDataSetChanged()_ is called on the adapter object, causing the list of cards to be updated with the latest sensor values. 

Each item in the list is described using a custom ViewHolder defined in the _LiveDashboardCardViewHolder.java_ class. This class also contains the function _setIndicatorColor()_ that determines which color the indicator in the card should be. 

For graphing purposes the popular [GraphView library](https://github.com/jjoe64/GraphView) by github user jjoe64 was adapted for use as a real-time graph.

## Quiet Mode -  _[patientViewFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/patientViewFragment.java)_
The quiet mode page uses the [custom-analog-clock-view library](https://github.com/rosenpin/custom-analog-clock-view) by github user rosenpin to display an analog clock. Additionally, the page contains a "SOS" button. The action in response to the button-click is defined in _MainActivity.java_ by implementing the abstract method _patientViewFragment.onFragmentInteraction_.              

## Alert History -  _[historyFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/historyFragment.java)_
The fragment uses a RecyclerView object to display a list of historical alerts. The custom adapter is defined in _historyRecyclerViewAdapter.java_.

## Settings - _[SettingsFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/SettingsFragment.java)_
The settings offered in the Settings Page are defined in the XML file _preferences.xml_.

## About - _[AboutFragment.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/newGUI/AboutFragment.java)_

The AboutFragment makes use of a library called [android-about-page](https://github.com/medyo/android-about-page) created by github user medyo. In order to customise the page, the styles of the original library are overridden in _styles.xml_.


# Wireless Communication Components
### Bluetooth Low Energy Service - _[BluetoothService.java](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/Android/Patient24/app/src/main/java/com/frieling/android/Patient24App/bluetooth/BluetoothService.java)_
This service is based on the _TemplateService_ created by NordicSemiconductor in the [nRF-Toolbox App](https://github.com/NordicSemiconductor/Android-nRF-Toolbox). 

The _BluetoothService_ class creates an instance of the _BluetoothManager_ that handles all the BLE logic required to communicate with the device. It also implements the _BluetoothManagerCallbacks_ that are called when new data is received for  particular BLE service. Namely, those callbacks are: 
* onBatteryLevelChanged
* onTemperatureMeasurementReceived
* onStepCountReceived
* onBloodOxReceived
* onSampleValueReceived
The callbacks parse the received data and broadcast the measurement to the MainActivity broadcast receiver. 

The _BluetoothManager_ extends the BleManager which handles most of the bluetooth events itself and propagates relevant data. 
The BluetoothManager connects to the services and their characteristics provided by the BLE device inside the functions _isRequiredServiceSupported_ and _isOptionalServiceSupported_. It also defines the callbacks  that are used when a notification is received for each of the characteristics, using the _BatteryManagerGattCallback_ member function _setNotificationCallback_.

### NFC
The app's response to an NFC tag being detected is defined in the Main Activity. The function _onNewIntent_ determines whether the intent was received from an NFC chip. If so, _readFromIntent()_ is called, which in turn uses the function _buildTagViews_ to parse the device name from the text/plain message in the NDEF record. 

### SMS
The SMS functionality is implemented using the SMSManager library included in the Android-SDK. 
