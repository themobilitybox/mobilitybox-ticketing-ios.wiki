# Overview

The Mobilitybox Ticketing Library for iOS v9 supports the functionality of reactivate Coupons multiple times.


# Setup Mobilitybox

If you setup the `Mobilitybox` with a custom URL, make sure that you use from now on the Mobilitybox API v9:

```swift
Mobilitybox.setup(apiConfig: MobilityboxAPI.Config(apiURL: "https://api.themobilitybox.com/v9"))
```

--- 

# Multiple Coupon Reactivation


Starting with version 9 of the Mobilitybox Ticketing Library for iOS, coupons can now be reactivated multiple times using the same reactivation_key. Each reactivation returns the same ticket_id, enabling seamless multi-app support without the need for state restoration or monthly sharing.

## ! Important Notes on Reactivation before Migration

Before migrating to version 9 of the Mobilitybox Ticketing Library for iOS, please review the following important behavior changes related to ticket reactivation. These changes may impact how tickets are stored and managed in your app.

When a `MobilityboxTicket` is successfully reactivated, its `wasReactivated: Bool?` property will be set to true. It is important to persist this updated state after receiving the completion callback to avoid triggering additional reactivations or re-adding the same ticket to the app.

In addition, it is strongly recommended to compare the ticket_id of the returned `MobilityboxTicketCode` with the IDs of any existing tickets. This ensures that duplicate entries are not inadvertently added to the app.


## Updated reactivate Function

A new optional parameter `checkIfCouponIsReactivatable: Bool?` has been added to the `MobilityboxTicket.reactivate()` function:

```swift
public func reactivate(
    identificationMedium: MobilityboxIdentificationMedium? = nil, 
    tariffSettings: MobilityboxTariffSettings? = nil, 
    checkIfCouponIsReactivatable: Bool? = true, // <= NEW
    onSuccess completion: @escaping ((MobilityboxTicketCode) -> Void), 
    onFailure failure: ((MobilityboxError?) -> Void)? = nil
)
```

## Behavior in SDK Versions Prior to v9

In versions prior to v9, the SDK automatically sets `checkIfCouponIsReactivatable` to true. This causes the SDK to validate that the subscription's `coupon_reactivatable` attribute is true before initiating the reactivation request.

## Skipping the Reactivation Check

If you want to skip this validation in v9 or later, explicitly set `checkIfCouponIsReactivatable` to false when calling `reactivate()`. This allows the coupon to be reactivated regardless of the subscription's `coupon_reactivatable` flag.