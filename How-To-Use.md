# Data Models

## Mobilitybox API

The `MobilityboxAPI` Class is initialized with an `apiURL` and can be passed to other data models to ensure which Mobilitybox backend API is been used (production, integration, etc. )

<br>

```swift
import Mobilitybox

let mobilityboxAPI = MobilityboxAPI(apiURL: "https://api-integration.themobilitybox.com/v2")
```

<br>

## Mobilitybox Coupon

The `MobilityboxCoupon` Class contains a `MobilityboxProduct` and the information if the coupon was activated. The basic concept of creating a `MobilityboxCoupon` is to initialize `MobilityboxCouponCode` with your received `couponId` from the booking process and fetch it with: 

`MobilityboxCouponCode.fetchCoupon(completion: (MobilityboxCoupon) -> ())`

<br>

```swift
import Mobilitybox

let mobilityboxAPI = MobilityboxAPI(apiURL: "https://api-integration.themobilitybox.com/v2")
var coupon: MobilityboxCoupon

MobilityboxCouponCode(couponId: "mobilitybox-coupon-abcdef", mobilityboxAPI: mobilityboxAPI).fetchCoupon(completion: { fetchedCoupon in
    coupon = fetchedCoupon
})

```

<br>

### Coupon Activation

You can activate a Coupon by calling the activate function. 

>**Attention:** the `MobilityboxIdentificationMedium.identification_medium_json` has to contain user data conforming the identification medium schema of the booked product of the Coupon.

`MobilityboxCouponCode.activate(identificationMedium: MobilityboxIdentificationMedium, completion: (MobilityboxTicketCode) -> ())`

<br>

## Mobilitybox Ticket

A `MobilityboxTicket` contains all relevant information to show a Ticket to the control personal in public transport. The `MobilityboxTicket` is received similar to the Coupon. To create it, you have to call:
 
`MobilityboxTicketCode.fetchTicket(completion: (MobilityboxTicket) -> ())`

A `MobilityboxTicketCode` is received in the completion callback after activating a Coupon.

> **Attention:** The ticket activation and generation is an async process. You will receive directly a `ticketId` but it could take some seconds until the ticket is available to fetch in the backend. The `fetchTicket` function tries 5 times in a 2 seconds interval to get the ticket. In some circumstances it could be that the ticket wasn't ready, so you have to call `fetchTicket` again if the completion callback wasn't called.

<br> 

> **Attention:** The Mobilitybox API is build in a way that a ticket can only be fetched once. So make sure to save ticket when receiving it.

<br>

```swift
import Mobilitybox

let mobilityboxAPI = MobilityboxAPI(apiURL: "https://api-integration.themobilitybox.com/v2")
var ticket: MobilityboxTicket

MobilityboxTicketCode(ticketId: "mobilitybox-ticket-abcdef", mobilityboxAPI: mobilityboxAPI).fetchTicket(completion: { fetchedTicket in
    ticket = fetchedTicket
})
```

<br>

## Mobilitybox Identification Medium

The `MobilityboxIdentificationMedium` class contains a json string containing a identification medium based on the identification medium schemas provided by products. (JSON Schema describing which user data is needed to activate a Coupon)

Example: `"{\"identification_medium\":{\"photo_id\":{ ... }}}"`

<br>

## Mobilitybox Ticket Rendering Engine

The `MobilityboxTicketRenderingEngine` is used to tell the `MobilityboxTicketInspectionView` how to display the ticket data. To prevent that the `MobilityboxTicketInspectionView` is initializing a new render engine every time when it's used you can create it once and pass it as reference when you use the inspection view.

<br>

```swift
let ticketRenderEngine = MobilityboxTicketRenderEngine(mobilityboxAPI: MobilityboxAPI)
```

<br>

# Views 

There are basic SwiftUI Views to integrate a full interaction flow from displaying a Coupon, to activating it with the identification form up to displaying a ticketing and inspect it.

> **Note:** The Mobilitybox Ticketing Package can be used with UIKit and Storyboards by using it with a `UIHostingController`. For more details and examples check out: [Storyboard Example](https://github.com/themobilitybox/mobilitybox-ticketing-ios-storyboard-example.git) or refer to the [UIHostingController Documentation](https://developer.apple.com/documentation/swiftui/uihostingcontroller).

<br>

## Mobilitybox Coupon View

To show a coupon in your App there is the `MobilityboxCouponView`. It renders a coupon/ticket shaped Element, containing information like the name and the validity of the corresponding Ticket. You have to pass a Binding to a `MobilityboxCoupon` element.

<br>

```swift
MobilityboxCouponView(coupon: Binding<MobilityboxCoupon>)
```

<br>

## Mobilitybox Ticket View

Similar to the Coupon View you can show a Ticket with the `MobilityboxTicketView` inside of a list.

<br> 

```swift
MobilityboxTicketView(ticket: Binding<MobilityboxTicket>)
```
<br>

## Mobilitybox Card View

To unify the usage of the coupon and ticket view you can use the `MobilityboxCardView`. Depending on the argument passed it renders a `MobilityboxCouponView`, `MobilityboxTicketView` or a `MobilityboxLoadingView`, which is a loading skeleton looking like the coupon and ticket view.


## Mobilitybox Identification View

The `MobilityboxIdentificationView` shows a form where it asks for the minimal amount of user personal information needed in that region to get the ticket. Often there is a selection of multiple options. 

You have to pass a `MobilityboxCoupon` and a callback function, which is called when the activate button is pressed. After this action the coupon will be activated in the background and a `MobilityboxTicketCode` is received.

<br>

```swift
MobilityboxIdentificationView(coupon: MobilityboxCoupon, activateCouponCallback: ((MobilityboxCoupon, MobilityboxTicketCode) -> Void))
``` 

<br>

## Mobilitybox Ticket Inspection View 

To inspect a Ticket and display all information needed to show in front of ticket inspector use the `MobilityboxTicketInspectionView`. You need to pass a `MobilityboxTicket` and a `MobilityboxTicketRenderingEngine`.

<br>

```swift
MobilityboxTicketInspectionView(ticket: MobilityboxTicket, renderEngine: MobilityboxTicketRenderingEngine)
``` 

<br>

## Navigate between different Views

In SwiftUI you can use the `MobilityboxNavigationLink` as wrapper to navigate between the different views. You can pass an optional `linkType` to decide if the navigation destination should be presented modally or be pushed like the default navigation link behavior.

For example rendering a Coupon and navigating to the Identification View when clicking on it:

<br>

```swift
MobilityboxNavigationLink(linkType: .modal) {
    MobilityboxCardView(coupon: $coupon)
} navigationDestination: {
    MobilityboxIdentificationView(coupon: $coupon, activateCouponCallback: activateCouponCallback)
}
```

<br>
