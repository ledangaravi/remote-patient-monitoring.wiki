Welcome to the Smartphone Application Wiki for Patient24.
<p align="center">
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/smartphone%20applications/screen_record.gif" width="250" />
</p>

This section documents the design history as well as the technical implementation of both the iOS and Android App. 
  * [[Functional Overview|Smartphone Applications#Functional Overview]]
  * [[App Design History]]
  * [[Android App]]
  * [[iOS App]]

### Functional Overview
The patient24 smartphone apps for iOS and Android act as a base station for the wearable. The app has several key features.

#### 1. Displaying live sensor data 
* Includes a live graph

#### 2. Connects to the wearable
* Connection is established using Bluetooth Low Energy (BLE)

#### 3. Generates and displays alerts
* Using "dumb" thresholds
* Using anomaly detection models

#### 4. Transmits alerts to carers or loved ones
* Phone number can be specified on settings page

#### 5. "Quiet Mode" for patients
* App functionality is hidden from the patient
* Simple screen containing an SOS button that contacts the carer

#### 6. (pending) Transmit data to the NHS databases 