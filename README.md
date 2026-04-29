# vc

A small UIKit storyboard exercise that practices pushing between several view controllers. A `UINavigationController` chains three colored screens together with "go to red", "go to yellow", and "back to blue" buttons.

## Features
- Three storyboard scenes connected via show segues ("View Controller", "2vc", "3vc")
- Navigation controller as the root, providing the default back button
- Buttons titled "go to red", "go to yellow", and "back to blue" drive navigation
- Code-side `ViewController.swift` is intentionally minimal - all the wiring lives in `Main.storyboard`

This is a small UIKit learning exercise about view controller navigation.

## Tech
UIKit - Storyboard - `UINavigationController` - Swift 5 - iOS

## Run
Open `vc.xcodeproj` in Xcode and run on the iOS simulator.
