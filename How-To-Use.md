# How To Use

## Mobilitybox Coupon

The `MobilityboxCoupon` Class contains a `MobilityboxProduct` and the information if the coupon was activated.

You receive a `MobilityboxCoupon` when you initialize a `MobilityboxCouponCode` with your received `couponId` from the booking process and fetch the Coupon.

```swift
import MobilityboxSDK

var coupon: MobilityboxCoupon

MobilityboxCouponCode(couponId: "mobilitybox-coupon-abcdef").fetchCoupon(completion: { fetchedCoupon in
    coupon = fetchedCoupon
})

```

## Mobilitybox Coupon View

To show a coupon in your App there is the `MobilityboxCouponView`. It renders a coupon/ticket shaped Element, containing information like the name and the validity of the corresponding Ticket. You have to pass a Binding to a `MobilityboxCoupon` element.

```swift
MobilityboxCouponView(coupon: Binding<MobilityboxCoupon>){}
```

### Example

The following example showing how to create a list of Coupons in your App.

#### SwiftUI

```swift
import SwiftUI
import MobilityboxSDK

struct CouponsView: View {
    let couponIds = ["mobilitybox-coupon-abcdef1", "mobilitybox-coupon-abcdef2", "mobilitybox-coupon-abcdef3", ...]
    @State var coupons: [MobilityboxCoupon]!

    var body: some View {
        NavigationView {
            VStack {
                List {
                    ForEach($coupons, id: \.id) { coupon in
                        VStack {
                            MobilityboxCouponView(coupon: coupon){}
                        }
                        .listRowInsets(EdgeInsets(top: 0, leading: 10, bottom: 0, trailing: 10))
                        .listRowBackground(Color.white.opacity(0.0))
                    }
                }
            }
        }.onAppear(perform: loadCoupons)
    }

    private func loadCoupons() {
        for couponId in couponIds {
            MobilityboxCouponCode(couponId: couponId).fetchCoupon(completion: { fetchedCoupon in
                self.coupons.append(fetchedCoupon)
            })
        }
    }
}
```

#### UIKit

```swift

```


## Mobilitybox Identification View

The `MobilityboxIdentificationView` shows a form where it asks for the minimal amount of user personal information needed in that region to get the ticket. Often there is a selection of multiple options. 

You have to pass a `MobilityboxCoupon` and a callback function, which is called when the the activate button is pressed. After this action the coupon will be activated in the background and a `MobilityboxTicketCode` is received.

```swift
MobilityboxIdentificationView(coupon: MobilityboxCoupon, activateCouponCallback: ((MobilityboxCoupon, MobilityboxTicketCode) -> Void))
``` 

You can also activate a Coupon without using the `MobilityboxIdentificationView` by calling the activate function. 
**Attention:** the `MobilityboxPassenger.identification_medium_json` has to contain user data conforming the identification medium schema of the booked product of the Coupon.

```swift
var coupon: MobilityboxCoupon
coupon.activate(passenger: MobilityboxPassenger, completion: (MobilityboxTicketCode) -> Void)
```

### Mobilitybox Passenger

The `MobilityboxPassenger` class contains a json string containing a identification medium based on the identification medium schemas provided by products. (JSON Schema describing which user data is needed to activate a Coupon)

Example: `"{\"identification_medium\":{\"photo_id\":{ ... }}}"`

## Mobilitybox Ticket

A `MobilityboxTicket` contains all relevant information to show a Ticket to the control personal in public transport. 
 
The `MobilityboxTicket` is received similar to the Coupon. To create it, you have to call the fetchTicket from a `MobilityboxTicketCode` (received in the callback after activating a Coupon).

```swift
import MobilityboxSDK

var ticket: MobilityboxTicket

MobilityboxTicketCode(ticketId: "mobilitybox-ticket-abcdef").fetchTicket(completion: { fetchedTicket in
    ticket = fetchedTicket
})
```

## Mobilitybox Ticket View

Similar to the Coupon View you can show a Ticket with the `MobilityboxTicketView` inside of a list.

## Mobilitybox Ticket Inspection View and Render Engine

To show a Ticket you can use the `MobilityboxTicketInspectionView`. You need to pass a `MobilityboxTicket` and a `MobilityboxTicketRenderingEngine`.


## Navigate between different Views

In SwiftUI you can pass a `MobilityboxNavigationLink` as additional parameter to the Mobilitybox Coupon and Ticket Views. When these are wrapped by a `NavigationView` you get navigated to the provided View. 

For example rendering a Coupon and navigating to the Identnification View when clicking on it:

```swift
MobilityboxCouponView(coupon: coupon){
    MobilityboxNavigationLink {
        MobilityboxIdentificationView(coupon: coupon, activateCouponCallback: activateCouponCallback)
    }
}
```
