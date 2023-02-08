# Swift Package Manager

The Mobilitybox Ticketing Package for iOS can be consumed via Swift Package Manager. 

1. Go to the project file and select in the XCode menu File > Add Packages...
2. Insert https://github.com/themobilitybox/mobilitybox-ticketing-ios.git as the URL, press Enter to pull in the package.
3. Select the Package Version or Dependency Rule which you want to add and click Add Package
3. At this point, everything should be fetched and loaded up. Select the "Mobilitybox" package and then press Add Package.
5. Now the Mobilitybox package can be imported in your code.

```swift
import Mobilitybox
```

<br>

# CocoaPods Dependency Manager

The Mobilitybox Ticketing Package for iOS can be consumed as Pod via CocoaPods Dependency Manager. 

#### From scratch:

1. Install CocoaPods (checkout the [CocoaPods Website](https://cocoapods.org) for a detailed description)

    ```sh
    sudo gem install cocoapods
    ```

2. Initialize the dependencies file (Podfile) for your Project

    ```sh
    pod init
    ```

3. Add the Mobilitybox Ticketing Package dependency in the targets list

    ```ruby
    target 'YourAppName' do
        use_frameworks!
        pod 'mobilitybox-ios-sdk', '~> 3.0'
    end
    ```

4. Install Dependencies

    ```sh
    pod install
    ```

5. Make sure to always open the Xcode workspace instead of the project file when building your project:

    ```sh
    open YourAppName.xcworkspace
    ```

6. Now the Mobilitybox package can be imported in your code.

    ```swift
    import mobilitybox_ios_sdk
    ```

<br>

#### When already using CocoaPods dependencies

1. Add the Mobilitybox Ticketing Package dependency in the targets list

    ```ruby
    target 'YourAppName' do
        use_frameworks!
        pod 'mobilitybox-ios-sdk', '~> 3.0'
    end
    ```

2. Install Dependencies

    ```sh
    pod install
    ```

3. Now the Mobilitybox package can be imported in your code.

    ```swift
    import mobilitybox_ios_sdk
    ```