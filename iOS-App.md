# Overview

This page provides the documentation for the iOS app of Patient24. All relevant resources can be accessed through the blue links.


* #### [Graphical User Interface](#Graphical-User-Interface)
    * [Main Activity](#main-activity)
* #### [Pages, Features and their Interaction](#Pages,-Features-and-their-Interaction)
* #### [Bluetooth Backend](#bluetooth-backend)
    * [Main Activity](#main-activity)
    * [Main Activity](#main-activity)
* #### [Graphical User Interface](#Graphical-User-Interface)

# Technical Implementation

This section goes through and explains how the code for the iOS app works, as well as provides the resources used to accomplish it. In order to simplify this process, the app implementation has been divided into three main sections: Bluetooth backend, graphical user interface (GUI) and interaction of pages. The development platform used to create the app is Apple’s XCode and the programming language is Swift. Hence the main refrence for the code is the [Apple Developer Documentation Website](https://developer.apple.com/documentation/).

###   Graphical User Interface

As mentioned in the design history section, the GUI of this app is based on Google’s [Material Design]( https://material.io/design/). This platform provides many useful components which can be fount on their [GitHub page]( https://github.com/material-components/material-components-ios). There are two main components used in the app. The first is [Cards](https://github.com/material-components/material-components-ios/tree/develop/components/Cards) which were used to display the measurements coming from the device, the reason they were used is their attractive design and their ability to expand to show more information. The specific object used throughout the code is _MDCCardCollectionCell()_ which allow multiple instances (a collection) of the card object which can easily be configured to look and function the same. The second main component used is [AppBar]( https://github.com/material-components/material-components-ios/tree/develop/components/AppBar) which displays information and actions relating to a given page such as the title and the menu button. The object used in the code to instatiate the Appbars in _MDCAppBarViewController()_.

### Pages, Features and their Interaction

Due to the way XCode works, each page is usually its own custom class that is a variant of (inherits from) Apple’s [UIViewController](https://developer.apple.com/documentation/uikit/uiviewcontroller) class that allows a great deal of flexibility when it comes to designing pages and features. The app contains a main page (main dashboard), that serves multiple purposes including displaying the measurements coming from the device, having the Bluetooth backend as well as instantiating the other pages (by calling the menu page). The custom class for this page is [HomeViewController.swift](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/iOS/Full%20App/Shrine/HomeViewController.swift). It contains the method _viewdidload()_ which is responsible for loading the page with all its features upon instantiation. This includes all design specifications such as theme, background colour etc as well as loading all the cards that contain the measurements. As an example, the following is an snippet of a function that is called during _viewdidload()_ where the cards are all loaded:

```swift
override func collectionView(_ collectionView: UICollectionView,
                               cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
let cell = self.collectionView?.dequeueReusableCell(withReuseIdentifier: "ProductCell",
                                                        for: indexPath) as! ProductCell
    // Set the properties of the cell

    let product = Catalog.productAtIndex(index: indexPath.row)

    cell.imageView.image = UIImage(named: product.imageName)!.withRenderingMode(.alwaysTemplate)

    cell.imageView.tintColor = GMColor.imperialblue()

    cell.nameLabel.text = product.productName

    cell.priceLabel.text = product.price

    cell.indexPath = indexPath

    cell.delegate = self

    cell.updateChart()

    return cell }
````
Where _product_ refers to an array that contains all the measurements (services) that will have their own card.

Moreover, this class is linked to the other classes (pages) by having a menu button with a function that creates and presents an object of the menu class called [MenuViewController.swift](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/iOS/Full%20App/Shrine/MenuViewController.swift). This happens as shown below:
````swift 
   @objc func menuItemTapped(sender: Any) {
    let menu:MenuViewController = UIStoryboard(name: "Main", bundle: nil).instantiateViewController(withIdentifier: "menu") as! MenuViewController
    self.present(menu, animated: false, completion: nil)
}
````
Hence if the button is tapped, a _MenuViewController_ appears on screen. The purpose of this class is to be a method of navigating between all the pages. It contains a similar _viewdidload()_ to the _HomeViewController_ where all the design features are initiated. The rest of the code for this class is effectively buttons that present the rest of the pages, each one with a customised transition animation. As an example, the following is the presentation (instantiation) of the “Quiet mode” page that transitions from right to left:
````swift 
@IBAction func quietb(_ sender: Any) {
        let quiet: quietMode  = UIStoryboard(name: "Main", bundle: nil).instantiateViewController(withIdentifier: "quiet") as! quietMode
        let transition = CATransition()
        transition.duration = 0.3
        transition.type = kCATransitionPush
        transition.subtype = kCATransitionFromRight
        transition.timingFunction = CAMediaTimingFunction(name: kCAMediaTimingFunctionEaseInEaseOut)
        view.window!.layer.add(transition, forKey: kCATransition)
        self.present(quiet, animated: false, completion: nil)
     }
````
 Moreover, the rest of the pages (classes) follow a similar pattern, they all have a _viewdidload()_ method that does effectively the same thing. The rest of their code is the implementation of the rest of their functions which is specific to a page. It is worth mentioning that adding a feature to page can be done in two different methods, the first one is by programming it which is the case with all the examples shown above. The second method is using apple’s  [Storyboard]( https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/Storyboard.html) which is a essentially a drawing board for the page where you can manually add features like buttons, labels etc…  Some features that are worth mentioning are the text message service in [quiteMode.swift](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/iOS/Full%20App/Shrine/quietMode.swift) that uses a [MFMessageComposeViewController]( https://developer.apple.com/documentation/messageui/mfmessagecomposeviewcontroller) to send messages. Similarly, [about.swift](https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/iOS/Full%20App/Shrine/about.swift) uses a [MFMailComposeViewController]( https://developer.apple.com/documentation/messageui/mfmailcomposeviewcontroller) to give the user the option to send emails to the Patient24 team.

###   Bluetooth Backend 

This Bluetooth Low Energy (BLE) implementation is based on apple’s Core Bluetooth module and resources are Apple’s [Core Bluetooth Programming Guide]( https://developer.apple.com/library/archive/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/AboutCoreBluetooth/Introduction.html) and this [online tutorial](https://www.raywenderlich.com/231-core-bluetooth-tutorial-for-ios-heart-rate-monitor). The primary components are Centrals and Peripherals. Where a central is the object that receives date from a Bluetooth device (in this case the user’s phone), and a peripheral is the Bluetooth device that publishes data to be received by other devices. Simply said, once a central connects to a peripheral, the peripheral sends packets of data which are either services (specific function of device) or characteristics (provide more details about a service). For example, a service is heart rate, and a characteristic of the service is a hear rate measurement.
The following is a summary of the functions of the Central and Peripheral in the Patient24 app as shown in the code at the end of [homeviewcontroller.swift]( https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Smartphone%20Apps/iOS/Full%20App/Shrine/HomeViewController.swift).

**Central**

The central functions are managed by a central manager (and delegate). The fist method is _centralManagerDidUpdateState()_ which simply tracks and update the state of the central (for example: powered on). The next major function is for discovering peripherals; when the Bluetooth button in the app is tapped, _central.scan()_ is called which scans for advertising peripherals (specially health related). Next, discovered peripherals are added to an array (list) from which the user can choose what device to connect to, as shown below:
````swift 

    func centralManager(_ central: CBCentralManager, didDiscover peripheral: CBPeripheral, advertisementData: [String : Any], rssi RSSI: NSNumber) {
        print(peripheral.name!)
        if peripherals.contains(peripheral){
        }
        else{
        peripherals.append(peripheral)
        }
        let alert = UIAlertController(title: "Connect to a device:", message: nil, preferredStyle: .alert)
        for p in peripherals{
            print(p.name!)
            alert.addAction(UIAlertAction(title: p.name, style: .default, handler: { action in
                self.heartRatePeripheral = peripheral
                self.heartRatePeripheral.delegate = self
                self.centralManager.stopScan()// stop scanning once HRM is found
                self.centralManager.connect(self.heartRatePeripheral)
            }))
        }
        alert.addAction(UIAlertAction(title: "Search again", style: .default, handler: { action in
            self.centralManager.scanForPeripherals(withServices: [hearRateserviceCBUUID])
        }))
        alert.addAction(UIAlertAction(title: "Cancel", style: .default, handler: nil))
        
        self.present(alert, animated: true)
        
    }
````

**Peripheral**

Similarly, the peripheral functions the managed by a peripheral manager (or delegate). Once a central has connected to the peripheral, the peripheral manager delegate must discover the services offered by the device, the characteristics of that service as well as how to read the values of a characteristic. The following shows how blood oxygen is read after it has been received (is simply reads a 32 bit array from right to left):

````swift 
        case bloodOxygenCharacteristicCBUUID:
            let characteristicData = characteristic.value
            let byteArray = [UInt8](characteristicData!)
            let bloodoxint = (Int(byteArray[0]) << 24) + (Int(byteArray[1]) << 16) + (Int(byteArray[2]) << 8) + Int(byteArray[3])
            let bloodox = String(bloodoxint)
````


### Going Further

If the need arises, more features and pages can be added to this app fairly simply by following the same style of the existing pages. If a new page is needed, a new custom class must be created for it, and by adding a similar _viewdidload ()_ method to the rest of the pages, it will have the same theme and design. It would be possible to manually adjust the page by creating a new Storyboard controller for it and linking it to its newly created class. As fair as Bluetooth is concerned, since the backend for it is ready, it is straightforward to add new services/characteristics by following the same pattern as the rest.

