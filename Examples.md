# Static Coupon List

The following example showing how to create a static list of Coupons in your App.

```swift
import SwiftUI
import Mobilitybox

struct CouponsView: View {
    let couponIds = ["mobilitybox-coupon-abcdef1", "mobilitybox-coupon-abcdef2", "mobilitybox-coupon-abcdef3", ...]
    @State var coupons: [MobilityboxCoupon]!

    init() {
        Mobilitybox.setup(apiConfig: MobilityboxAPI.Config(apiURL: "https://api.themobilitybox.com/v2"))
    }

    var body: some View {
        NavigationView {
            VStack {
                List {
                    ForEach($coupons, id: \.id) { coupon in
                        VStack {
                            MobilityboxCardView(coupon: $coupon)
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

