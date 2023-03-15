# Data Models

## Mobilitybox

The first step is to call the `setup` method from the `Mobilitybox` class. This initializes some features used internally by the sdk. 
You can also pass a `MobilityboxAPI.Config` to define which Mobilitybox API Backend Environment is used (f.e. production, integration, alpha etc. )

<br>

```swift
import Mobilitybox

Mobilitybox.setup()
// or: 
Mobilitybox.setup(apiConfig: MobilityboxAPI.Config(apiURL: "https://api.themobilitybox.com/v3"))

```

<br>

## Mobilitybox Coupon

The `MobilityboxCoupon` Class contains a `MobilityboxProduct` and the information if the coupon was activated. The basic concept of creating a `MobilityboxCoupon` is to initialize `MobilityboxCouponCode` with your received `couponId` from the booking process and fetch it with: 

`MobilityboxCouponCode.fetchCoupon(completion: (MobilityboxCoupon) -> ())`

Or optional with a failure callback:

`MobilityboxCouponCode.fetchCoupon(onSuccess completion: (MobilityboxCoupon) -> (), onFailure failure: ((MobilityboxError?) -> Void)?)`

<br>

```swift
import Mobilitybox

var coupon: MobilityboxCoupon

// only success callback:
MobilityboxCouponCode(couponId: "mobilitybox-coupon-abcdef").fetchCoupon { fetchedCoupon in
    coupon = fetchedCoupon
}

// success and failure callback:
MobilityboxCouponCode(couponId: "mobilitybox-coupon-abcdef").fetchCoupon { fetchedCoupon in
    coupon = fetchedCoupon
} onFailure: { mobilityboxError in
    puts(mobilityboxError)
}

```

<br>

### Coupon Activation

You can activate a Coupon by calling the activate function. 

>**Attention:** the `MobilityboxIdentificationMedium.identification_medium_json` has to contain user data conforming the identification medium schema of the booked product of the Coupon.

`MobilityboxCoupon.activate(identificationMedium: MobilityboxIdentificationMedium, completion: (MobilityboxTicketCode) -> ())`

Additionally you can also pass the `activationStartDateTime: Date` to specify the time when the ticket should be valid from.

Or optionally with a failure callback: 

`MobilityboxCoupon.activate(identificationMedium: MobilityboxIdentificationMedium, activationStartDateTime: Date? = nil, onSuccess completion: (MobilityboxTicketCode) -> (), onFailure failure: ((MobilityboxError?) -> Void)? = nil)

<br>

## Mobilitybox Ticket

A `MobilityboxTicket` contains all relevant information to show a Ticket to the control personal in public transport. The `MobilityboxTicket` is received similar to the Coupon. To create it, you have to call:
 
`MobilityboxTicketCode.fetchTicket(completion: (MobilityboxTicket) -> ())`

Or optional with a failure callback:

`MobilityboxTicketCode.fetchTicket(onSuccess completion: (MobilityboxTicket) -> (), onFailure failure: ((MobilityboxError?) -> Void)?)`

A `MobilityboxTicketCode` is received in the completion callback after activating a Coupon.

> **Attention:** The ticket activation and generation is an async process. You will receive directly a `ticketId` but it could take some seconds until the ticket is available to fetch in the backend. Use the failure callback of the `fetchTicket` method to check if it is a `MobilityboxError.retry_later` error. That means the ticket is not ready yet and you have to try later. We suggest a retry interval of 2 seconds in order to avoid unnecessary network requests.

<br> 

> **Attention:** The Mobilitybox API is build in a way that a ticket can only be fetched once. So make sure to save ticket when receiving it.

<br>

```swift
import Mobilitybox

var ticket: MobilityboxTicket

// only success callback: 
MobilityboxTicketCode(ticketId: "mobilitybox-ticket-abcdef").fetchTicket(completion: { fetchedTicket in
    ticket = fetchedTicket
})

// or optional with a failure callback 
MobilityboxTicketCode(ticketId: "mobilitybox-ticket-abcdef").fetchTicket { fetchedTicket in
    ticket = fetchedTicket
} onFailure: { mobilityboxError in
    puts(mobilityboxError) 
    // if mobilityboxError == .retry_later then retry fetch after a few seconds
}
```

#### Ticket Validity

With `MobilityboxTicket.validity() -> MobilityboxTicketValidity` you can check which status the ticket has.
There are 3 states:
* `MobilityboxTicketValidity.future`: when the ticket is validity starts in the future
* `MobilityboxTicketValidity.valid`: when the ticket is currently valid
* `MobilityboxTicketValidity.expired`: when the ticket is expired and not valid anymore


<br>


## Mobilitybox Identification Medium

The `MobilityboxIdentificationMedium` class contains a json string containing a identification medium based on the identification medium schemas provided by products. (JSON Schema describing which user data is needed to activate a Coupon)

Example: `"{\"identification_medium\":{\"photo_id\":{ ... }}}"`

<br>

## Identification View and Mobilitybox Ticket Rendering Engine

The `MobilityboxIdentificationViewEngine` and `MobilityboxTicketRenderingEngine` are used to tell the `MobilityboxIdentificationView` and `MobilityboxTicketInspectionView` how to display their content. To prevent the views from initializing an engine every time they are used, they are getting initialized when you call `Mobilitybox.setup`

<br>

## Subscriptions

When the `MobilityboxCoupon` belongs to a subscribable product, the Coupon contains a `subscription: MobilityboxSubscription` attribute. The activated Ticket can then be reactivated if the subscription was reordered with the Mobilitybox API. When the reactivation is successful it will return a `MobilityboxTicketCode`, similar to the coupon activate function.

`MobilityboxTicket.reactivate(onSuccess completion: (MobilityboxTicketCode) -> (), onFailure failure: ((MobilityboxError?) -> Void)?)`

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

You have to pass a `MobilityboxCoupon` and a callback function, which is called when the activate button is pressed. Optionally you can pass the `activationStartDateTime` which specify when the ticket should be valid from. After this action the coupon will be activated in the background and a `MobilityboxTicketCode` is received.

<br>

```swift
MobilityboxIdentificationView(coupon: MobilityboxCoupon, activateCouponCallback: ((MobilityboxCoupon, MobilityboxTicketCode) -> Void))
``` 

<br>

## Mobilitybox Ticket Inspection View 

To inspect a Ticket and display all information needed to show in front of ticket inspector use the `MobilityboxTicketInspectionView`. You need to pass a `MobilityboxTicket`.

<br>

```swift
MobilityboxTicketInspectionView(ticket: MobilityboxTicket)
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
