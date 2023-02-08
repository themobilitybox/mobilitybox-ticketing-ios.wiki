# Overview 

The Mobilitybox Ticketing Package for iOS is a library build in SwiftUI for embedding Mobilitybox public transit tickets within your iOS applications.

Order Tickets with the Mobilitybox API and receive Coupons for the individual ticket booked.
Activate Coupons and display the ticket within your App.

# Getting Started 

1. Add the Mobilitybox iOS SDK via package manager, CocoaPods or directly via GitHub Link to you iOS Project.
2. Initialize Mobilitybox with `Mobilitybox.setup()`
3. Create and Fetch a `MobilityboxCoupon` with your `couponId` received in the API booking process.
4. Activate the Coupon with the help of the `MobilityboxIdentificationView`.
5. Show the generated Ticket.

[Hot to Add Package](https://github.com/themobilitybox/mobilitybox-ticketing-ios/wiki/How-To-Add-Package) to your Project

[How To Use](https://github.com/vesputi/mobilitybox-ticketing-ios/wiki/How-To-Use)