[![Build](https://github.com/adsbynimbus/dynamic-price/actions/workflows/build.yml/badge.svg)](https://github.com/adsbynimbus/dynamic-price/actions/workflows/build.yml)
![GitHub Release](https://img.shields.io/github/v/release/adsbynimbus/dynamic-price?sort=semver&filter=Android%203*&display_name=release)
![GitHub Release](https://img.shields.io/github/v/release/adsbynimbus/dynamic-price?sort=semver&filter=Android%20Legacy*&display_name=release)
![GitHub Release](https://img.shields.io/github/v/release/adsbynimbus/dynamic-price?sort=semver&filter=iOS*&display_name=release)
# Dynamic Price

Dynamic Price integrates with the Google Mobile Ads SDK by appending key-value parameters from a
Nimbus bid to the Ad Manager request and rendering the ad when Nimbus wins the auction.

### Important
Publishers still on the 2.x Nimbus SDKs should update to **Nimbus Android 2.37.4** and **Nimbus iOS
2.34.1** for fixes and viewability improvements backported from 3.x.

## Table of Contents

- [Minimum Requirements](#minimum-requirements)
- [Integration](#integration)
    - [Android (Gradle)](#android-gradle)
    - [iOS (Swift Package Manager)](#ios-swift-package-manager)
- [Migration Guide](#migration-guide)
    - [Nimbus SDK 3.0 Migration Guide](#nimbus-sdk-30-update)
    - [Summary of Changes](#summary-of-changes)
    - [Android Migration (extension-google)](#android-migration-extension-google)
    - [iOS Migration (NimbusGAMKit)](#ios-migration-nimbusgamkit)
- [Usage Examples](#usage-examples)
    - [Banner Ad](#banner-ad)
    - [Interstitial Ad](#interstitial-ad)

## Minimum Requirements

| Platform                                     | Minimum Requirements                                                     |
|:---------------------------------------------|:-------------------------------------------------------------------------|
| [**Android Next Gen**](library/android)      | SDK 24 (Android 7.0), Kotlin 2.2, JVM 17, GMA Next Gen 1.6.0,  Nimbus 3.1.1 |
| [**Android Legacy**](library/android-legacy) | SDK 23 (Android 6.0), Kotlin 2.2, JVM 11, GMA (Legacy) 25.0.0, Nimbus 3.1.1 |
| [**iOS**](library/ios)                       | iOS 15.0, Swift 5.10, GMA 12, Nimbus 3.1.0                                  |

## Integration

### Android (Gradle)

Add the DynamicPrice library to your `build.gradle.kts` file:

```kotlin
dependencies {
    // For use with the Google Mobile Ads Next Gen SDK
    implementation("com.adsbynimbus.dynamicprice:dynamicprice:3.0.0")

    // For use with the Google Mobile Ads (Legacy) SDK
    implementation("com.adsbynimbus.dynamicprice:dynamicprice-legacy:3.0.2")
}
```

### iOS (Swift Package Manager)

Add the following dependency to your `Package.swift`:

```swift
let package = Package(
    dependencies: [
        .package(url: "https://github.com/adsbynimbus/dynamic-price", from: "3.0.0")
    ],
    targets: [
        .target(
            name: "YOUR_APP_TARGET",
            dependencies: [
                .product(name: "DynamicPrice", package: "dynamic-price")
            ]
        )
    ]
)
```

---

## Migration Guide

Before migrating to the modules in this repository, ensure your Ad Manager creatives have been
updated to include the new `na_show` event for displaying interstitials, which is backwards
compatible with all existing inventory running Dynamic Price with Nimbus Rendering.

```html
<script type="text/javascript" src="https://www.gstatic.com/afma/api/v1/google_mobile_app_ads.js" ></script>
<script type="text/javascript">
  admob.events.dispatchAppEvent("na_render", '{"na_id": "%%PATTERN:na_id%%", "ga_click": "%%CLICK_URL_UNESC%%"}');
  admob.events.addEventListener("onshow", () => admob.events.dispatchAppEvent("na_show", "na_show"));
</script>
```

### Nimbus SDK 3.0 Update

In addition to the changes listed below, please review the 3.0 Migration guide for information on
changes to Nimbus initialization, SDK Bidders, and replacing `NimbusRequest` / `NimbusAdManager` /
`NimbusRequestManager` with the new `Nimbus.bannerAd`, `Nimbus.interstitialAd`, and
`Nimbus.rewardedAd`, and `Nimbus.dynamicUnit` methods for retrieving an ad.

**Android**
- Migration Guide - [https://docs.adsbynimbus.com/docs/migrating-from-2.x/3.0-migration-guide-android](https://docs.adsbynimbus.com/docs/migrating-from-2.x/3.0-migration-guide-android)
- 3.0 Library Update - https://github.com/adsbynimbus/dynamic-price/pull/81
- 3.0 Legacy Sample App Update - [Commit 21fa8a9](https://github.com/adsbynimbus/dynamic-price/pull/81/commits/21fa8a933c50684caf78346c5c9344ee12a36b36)
- 3.0 Next Gen Sample App Update - [Commit 3d3233a](https://github.com/adsbynimbus/dynamic-price/pull/81/commits/3d3233a4ee0a8bc757a4e581d137a8754a0d8512)

**iOS**
- Migration Guide - [https://docs.adsbynimbus.com/docs/migrating-from-2.x/3.0-migration-guide-ios](https://docs.adsbynimbus.com/docs/migrating-from-2.x/3.0-migration-guide-ios)
- 3.0 Library Update - https://github.com/adsbynimbus/dynamic-price/pull/57
- 3.0 Sample App Update - [Commit baa6c30](https://github.com/adsbynimbus/dynamic-price/pull/57/commits/baa6c30951d5a326473a3019b8e6835c07a3c39f)

### Summary of Changes

#### Win / Loss (Android + iOS)

Win/Loss functionality has been removed on both platforms.

#### `AdRequest.applyDynamicPrice(nimbusResponse)` (Android + iOS)

`AdManagerAdRequest.Builder.applyDynamicPrice(nimbusResponse)` and
`AdManagerRequest.applyDynamicPrice(nimbusResponse)` extension methods have been removed.
Use `NimbusResponse.applyDynamicPrice(adRequest)` instead.

#### `applyDynamicPrice` iOS Only

The implementation on iOS has been updated to store the `NimbusResponse` in an LRU Cache
automatically when calling `NimbusResponse.applyDynamicPrice(AdManagerRequest)` for rendering in
`handleEventForNimbus`. It is no longer required to call `applyDynamicPrice` on the
`AdManagerBannerView` or `AdManagerInterstitialAd` objects.

#### `BannerView.handleEventForNimbus` (iOS Only)

The `handleEventForNimbus` extension method has been moved from `AdManagerBannerView` to
the `BannerView` class which requires a clean build if migrating from `NimbusGAMKit`. As such,
it is no longer required to cast the `banner` parameter of the `AppEventDelegate` callback to an `
AdManagerBannerView` before calling `handleEventForNimbus`.

### Android Migration (extension-google)

1. Remove `com.adsbynimbus.android:extension-google` from your `build.gradle(.kts)` file.
2. Add `com.adsbynimbus.dynamicprice:dynamicprice-legacy:3.+` to your `build.gradle(.kts)` file.
3. Remove all references to `GoogleAuctionData`, `RequestManager.notifyNoFill` and
`RequestManager.notifyImpression`. These classes and methods are no longer used and will be
removed in an upcoming release.
4. Replace `com.adsbynimbus.lineitem` and `com.adsbynimbus.google` imports with
`com.adsbynimbus.dynamicprice`. All classes have been duplicated into the new namespace and the
previous implementations will be removed in an upcoming release.
5. Replace `NimbusRequest.forBannerAd(position, format)` with `Nimbus.bannerAd(position, size)`
6. Replace `NimbusRequest.forInterstitialAd(position)` with `Nimbus.interstitialAd(position)`
7. Replace `NimbusRequest.forRewardedVideo(position)` with `Nimbus.rewardedAd(position)`
8. Replace `NimbusRequest.forDynamicUnit(position)` with `Nimbus.dynamicUnit(position)`
9. Replace `listener: AdController.Listener` with `onError: NimbusError.Listener` and
   `onEvent: AdEvent.Listener` parameters in `handleEventForNimbus`. Errors that occur before an
   impressions has fired will be sent to the Google Ad listener as well.
10. Replace all references of `NimbusAdManager/RequestManager.makeRequest()` with the suspend call to
`val nimbusResponse = Ad.fetch().response`
11. Ensure you are calling `nimbusResponse.applyDynamicPrice(request, mapping)`, other overrides
have been removed

### iOS Migration (NimbusGAMKit)

1. Remove the `NimbusGAMKit` library from your Swift Package or Xcode project.
2. Add the `https://github.com/adsbynimbus/dynamic-price` Swift Package and `DynamicPrice` library
to your application target using `from: "3.0.0`.
3. Update the nimbus-ios-sdk Swift Package to `from: 3.0.0` or remove the reference to
transitively import it from the `dynamic-price` package.
4. *Perform a clean build!* The change in step 4 can cause a build failure if using a stale build.
5. `NimbusGAMLinearPriceMapping` and `NimbusGAMLinearPriceGranularity` have been removed. Use
`LinearPriceMapping` and `LinearPriceGranularity` instead.
6. The `handleEventForNimbus` extension has been moved to the `BannerView` class so it is no longer
required to cast to `AdManagerBannerView` in the `AppEventDelegate` callback.
7. Replaced `listener: AdControllerDelegate?` with `onError: ((NimbusError) -> Void)?` and
`onEvent: ((AdEvent) -> Void)?` parameters in `handleEventForNimbus`. Errors that occur before an
impressions has fired will be sent to the Google Ad delegate as well.
8. Remove all references to `AdManagerBannerView.updatePrice`, `InterstitialAd.updatePrice`, and
`NimbusRequestManager.notifyError`. These methods have been deleted.
9. Remove all references to `NimbusRequestManager` and replace instances of `NimbusRequest` with the
3.x equivalent of `Nimbus.bannerAd`, `Nimbus.insterstitialAd`, and `Nimbus.rewardedAd` ad creation
methods and retrieve the `NimbusResponse` by calling `try? await nimbusAd.fetch().response`.
10. `AdLoader.loadDynamicPrice` and `AdManagerBannerView.loadDynamicPrice` have been deleted.
Replace any occurrences with the original load methods and ensure you are calling
`NimbusResponse.applyDynamicPrice(AdManagerRequest)` prior to calling
`(AdLoader/AdManagerAdView).load(AdManagerRequest)`.
11. Remove all occurrences of `AdManagerAdView.applyDynamicPrice` and
`InterstitialAd.applyDynamicPrice`. These methods are no longer required for Nimbus rendering and
have been deleted.
12. `InterstitialAd.presentDynamicPrice(from: )` has been deleted and should be replaced with the
original `InterstitialAd.present(from: nil)` method. The `DynamicPrice` SDK will automatically
present the Nimbus rendered interstitial after the Google interstitial has been presented.

---

## Usage Examples

### Banner Ad

**[Android](samples/android/src/main/kotlin/BannerAd.kt)**
```kotlin
suspend fun AdView.loadDynamicPrice(
    adUnitId: String,
    priceMapping: LinearPriceMapping,
) {
    // Create a new BannerAdRequest.Builder for each request
    val adManagerRequest = BannerAdRequest.Builder(
        adUnitId = adUnitId,
        adSize = AdSize.BANNER,
    )

    val nimbusRequest = Nimbus.bannerAd(
        position = adUnitId,
        size = com.adsbynimbus.AdSize.Banner,
    )

    // Request an ad from Nimbus
    runCatching {
        val nimbusResponse = nimbusRequest.fetch().response
        // Call applyDynamicPrice on the adManagerRequest
        nimbusResponse?.applyDynamicPrice(adManagerRequest, mapping = priceMapping)
    }

    return suspendCancellableCoroutine {
        val callback = object : AdLoadCallback<BannerAd> {
            override fun onAdFailedToLoad(adError: LoadAdError) {
                if (it.isActive) it.resumeWithException(RuntimeException(adError.message))
            }

            override fun onAdLoaded(ad: BannerAd) {
                // Set the AdEventCallback and call handleEventForNimbus in onAppEvent
                ad.adEventCallback = object : BannerAdEventCallback {
                    override fun onAppEvent(name: String, data: String?) {
                        // handleEventForNimbus is called when Nimbus wins the auction
                        ad.handleEventForNimbus(name, data)
                    }
                }
                if (it.isActive) it.resume(ad)
            }
        }
        // Send the adManagerRequest to Google
        loadAd(adRequest = adManagerRequest.build(), adLoadCallback = callback)
    }
}
```

**[iOS](samples/ios/Sources/AdManagerBannerView.swift)**
```swift
// The AppEventDelegate conformance on the AdManagerBannerView extension demonstrates the required
// usage of `handleEventForNimbus`. The object that implements the AppEventDelegate must be
// strongly retained through the lifecycle of the AdManagerBannerView.
extension AdManagerBannerView: @retroactive AppEventDelegate {
    public func adView(_ banner: BannerView, didReceiveAppEvent name: String, with info: String?) {
        banner.handleEventForNimbus(name: name, info: info)
    }

    func loadDynamicPrice(adRequest: AdManagerRequest, adUnitID: String) async {
        Task {
            // Set the appEventDelegate that includes the call to `handleEventForNimbus`
            self.appEventDelegate = self
            // Always create a new NimbusKit.InlineAd object for each request
            let nimbusResponse = try? await Nimbus.bannerAd(
                position: adUnitID,
                size: .banner,
            ).fetch().response

            // Apply Key-Values to AdManagerRequest
            nimbusResponse?.applyDynamicPrice(into: adRequest, mapping: DynamicPriceApp.mapping)

            // Send the adRequest to Google
            load(adRequest)
        }
    }
}
```

### Interstitial Ad

**[Android](samples/android/src/main/kotlin/InterstitialAd.kt)**
```kotlin
suspend fun loadDynamicPriceInterstitial(
    adUnitId: String,
    priceMapping: LinearPriceMapping,
): InterstitialAd? {
    // Create a new AdRequest.Builder for each request
    val adManagerRequest = AdRequest.Builder(adUnitId)

    val nimbusRequest = Nimbus.interstitialAd(position = adUnitId)

    // Request an ad from Nimbus
    runCatching {
        val nimbusResponse = nimbusRequest.fetch().response
        // Call applyDynamicPrice on the adManagerRequest
        nimbusResponse?.applyDynamicPrice(adManagerRequest, mapping = priceMapping)
    }

    return when (val adResponse = InterstitialAd.load(adRequest.build())) {
        is AdLoadResult.Success<InterstitialAd> -> adResponse.ad.apply {
            // Set the AdEventCallback and call handleEventForNimbus in onAppEvent
            adEventCallback = object : InterstitialAdEventCallback {
                override fun onAppEvent(name: String, data: String?) {
                    // handleEventForNimbus is called when Nimbus wins the auction
                    handleEventForNimbus(name, data)
                }
            }
        }
        else -> null
    }
}
```

**[iOS](samples/ios/Sources/AdManagerInterstitialAd.swift)**
```swift
// The AppEventDelegate conformance on the AdManagerInterstitialAd extension demonstrates the
// required usage of `handleEventForNimbus`. The object that implements the AppEventDelegate must be
// strongly retained through the lifecycle of the InterstitialAd.
extension AdManagerInterstitialAd: @retroactive AppEventDelegate {
    public func adView(_ interstitialAd: InterstitialAd, didReceiveAppEvent name: String, with info: String?) {
        interstitialAd.handleEventForNimbus(name: name, info: info)
    }
}

func loadDynamicPriceInterstitialAd(adUnitId: String) async throws -> InterstitialAd? {
    // Always create a new AdManagerRequest for each ad call
    let adRequest = AdManagerRequest()
    // Always create a new NimbusKit.InterstitialAd object for each request
    let nimbusResponse = try? await Nimbus.interstitialAd(position: adType.id).fetch().response
    // Apply Key-Values to AdManagerRequest
    nimbusResponse?.applyDynamicPrice(into: adRequest, mapping: DynamicPriceApp.mapping)

    // See samples/ios/Sources/DynamicPrice+Helper.swift for load async method
    let interstitialAd = try? await AdManagerInterstitialAd.load(with: adUnitId, request: adRequest)
    interstitialAd?.appEventDelegate = interstitialAd

    return interstitialAd
}

interstitialAd.present(from: nil)
```
