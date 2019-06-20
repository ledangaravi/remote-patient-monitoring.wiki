# Overview

This page provides the documentation for the iOS app of Patient24, it includes the full design history and evolution of the app as well as a detailed explanation of the technical implementation. All relavant resources can be accessed through the blue links.

# Design History

The starting point for this app was the iOS implementation of Bluetooth Low Energy (BLE) as this was the most essential function of the app, connecting to the device and receiving data. Therefore, using various resources including Apple’s official documentations of BLE as well as a tutorial on creating BLE iOS application from scratch, the first prototype of the app was created. It was simple one-page app that displayed certain measurements such as heart rate when connected to a heart rate monitor. Despite it’s simple user interface, the backend for BLE was established and could be easily modified to add more services and connect to more devices.

Moving on, the next step was to have a proper, professional looking graphical user interface (GUI) for navigating the app. It was also necessary the both the Android and iOS apps have similar if not identical GUIs. The solution to that was using Google’s Material Design which provided templates and classes for both iOS and Android. Hence, by building on a template for a shopping app called “Shrine”, a new GUI was designed and created for both apps that included expanding cards to show measurements as well as Google-style theme and menu buttons.

At this point, the features of both designs stated above were combined to create one app that had the Google Material Design’s GUI and the BLE backend. This task proved to be difficult at times due to the fact that the Material Design classes that were used interacted slightly differently to native iOS swift classes. 

Having made an app that performs the necessary functions and has a competent GUI, the next step was to finalize the app by adding extra features and functions. These included pages such as “Settings”, “Alert History”, “Quiet Mode”, “About” and a menu for navigating between the pages. All the pages mentioned required new classes and had to be configured to have the same theme and design. Finally, the colour scheme was decided to be based on Imperial College London’s colours, a designated Bluetooth button was implemented as well as SOS text messages and contact emails.


# Technical Implementation

This section goes through and explains how the code for the iOS app works, as well as provides the resources used to accomplish it. In order to simplify this process, the app implementation has been divided into three main sections: Bluetooth backend, graphical user interface (GUI) and interaction of pages. The development platform used to create the app is Apple’s XCode and the programming language is Swift. Hence the main refrence for the code is the [Apple Developer Documentation Website](https://developer.apple.com/documentation/).

###   Graphical User Interface

As mentioned in the design history section, the GUI of this app is based on Google’s [Material Design]( https://material.io/design/). This platform provides many useful components which can be fount on their [GitHub page]( https://github.com/material-components/material-components-ios). There are two main components used in the app. The first is [Cards](https://github.com/material-components/material-components-ios/tree/develop/components/Cards) which were used to display the measurements coming from the device, the reason they were used is their attractive design and their ability to expand to show more information. The specific object used throughout the code is _MDCCardCollectionCell()_ which allow multiple instances (a collection) of the card object which can easily be configured to look and function the same. The second main component used is [AppBar]( https://github.com/material-components/material-components-ios/tree/develop/components/AppBar) which displays information and actions relating to a given page such as the title and the menu button. The object used in the code to instatiate the Appbars in _MDCAppBarViewController()_.

### Pages, Features and their Interaction

Due to the way XCode works, each page is usually its own custom class that is a variant of (inherits from) Apple’s [UIViewController](https://developer.apple.com/documentation/uikit/uiviewcontroller) class that allows a great deal of flexibility when it comes to designing pages and features. The app contains a main page (main dashboard), that serves multiple purposes including displaying the measurements coming from the device, having the Bluetooth backend as well as instantiating the other pages (by calling the menu page). The custom class for this page is _HomeViewController.swift_. It contains the method _viewdidload()_ which is responsible for loading the page with all its features upon instantiation. This includes all design specifications such as theme, background colour etc as well as loading all the cards that contain the measurements. As an example, the following is an snippet of a function that is called during _viewdidload()_ where the cards are all loaded:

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

Moreover, this class is linked to the other classes (pages) by having a menu button with a function that creates and presents an object of the menu class called _MenuViewController.swift_. This happens as shown below:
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
 Moreover, the rest of the pages (classes) follow a similar pattern, they all have a _viewdidload()_ method that does effectively the same thing. The rest of their code is the implementation of the rest of their functions which is specific to a page. It is worth mentioning that adding a feature to page can be done in two different methods, the first one is by programming it which is the case with all the examples shown above. The second method is using apple’s  [Storyboard]( https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/Storyboard.html) which is a essentially a drawing board for the page where you can manually add features like buttons, labels etc…  Some features that are worth mentioning are the text message service in _quiteMode.swift_ that uses a [MFMessageComposeViewController]( https://developer.apple.com/documentation/messageui/mfmessagecomposeviewcontroller) to send messages. Similarly, _about.swift_ uses a [MFMailComposeViewController]( https://developer.apple.com/documentation/messageui/mfmailcomposeviewcontroller) to give the user the option to send emails to the Patient24 team.

###   Bluetooth Backend 

As stated in the design history, 

### Going Further

If the need arises, more features and pages can be added to this app fairly simply by following the same style of the existing pages. If a new page is needed, a new custom class must be created for it, and by adding a similar _viewdidload ()_ method to the rest of the pages, it will have the same theme and design. It would be possible to manually adjust the page by creating a new Storyboard controller for it and linking it to its newly created class. As fair as Bluetooth is concerned, since the backend for it is ready, it is straightforward to add new services/characteristics by following the same pattern as the rest.

