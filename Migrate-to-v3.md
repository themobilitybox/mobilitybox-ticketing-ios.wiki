The Mobilitybox Ticketing iOS SDK v3 introduces subscriptions and coupon/ticket reactivation and implements the changes to attributes by the Mobilitybox API v3. This document summarizes the most important changes and walks you through how to upgrade an application using v1 of the Mobilitybox Ticketing iOS SDK to v3.

## Setup Mobilitybox

If you setup the `Mobilitybox` with a custom URL, make sure that you use from now on the Mobilitybox API v3:

```swift
Mobilitybox.setup(apiConfig: MobilityboxAPI.Config(apiURL: "https://api.themobilitybox.com/v3"))
```

## Attribute Changes

```swift

// v1
MobilityboxTicket.couponId = "mobilitybox-coupon-uuid"
// v3
MobilityboxTicket.coupon_id = "mobilitybox-coupon-uuid"


// v1
MobilityboxProduct.validity_in_minutes = 60
// v3
MobilityboxProduct.duration_definition = "duration_in_minutes"
MobilityboxProduct.duration_in_minutes = 60


// v1
MobilityboxTicket.isValid() = true / false
// v3
MobilityboxTicket.validity() = MobilityboxTicketValidity.valid / MobilityboxTicketValidity.future / MobilityboxTicketValidity.expired

```
