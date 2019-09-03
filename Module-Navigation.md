**Specialized module** for simple implementation of **Navigation** functionality including **Signpost View** ([Full][3], [Simplified][4]), [Simple Lanes View][5], [Infobar][6], [Route Preview Controls][7], [Current Speed View][8], [Speed Limit View][9] and [Action Menu][10]. Every feature is **customizable** by end developer (can be turned **on/off** or **styled**).

Before you start, please use [README][1] to learn how to integrate this module into your project.

**NOTE:** This module uses custom global theme attributes. Please [define them first][2] or use/extend our predefined theme! (**otherwise, the app will crash :(** )

## Navigation - Default

The most basic example. It shows the Navigation module with **zero lines** of configuration. It also contains basic location access and permission logic. This sample use your current location as start position, so you can try the real navigation with it.
<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-android/screencasts/NAV_0_def.gif" alt="Preview"></p>

### Code
Xml
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <fragment
        android:id="@+id/navigationFragment"
        class="com.sygic.maps.module.navigation.NavigationFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</FrameLayout>
```

Activity
```kotlin
class NavigationDefaultActivity : CommonSampleActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_navigation_default)

        if (savedInstanceState == null) {
            createRoutePlanAndComputeRoute()
        }
    }

    private fun createRoutePlanAndComputeRoute() {
        requestLastValidLocation { lastValidLocation ->
            val routePlan = RoutePlan().apply {
                setStart(lastValidLocation)
                setDestination(GeoCoordinates(41.893056, 12.482778))
                routingOptions = RoutingOptions().apply {
                    transportMode = RoutingOptions.TransportMode.Car
                    routingType = RoutingOptions.RoutingType.Economic
                }
            }

            computePrimaryRoute(routePlan) { route ->
                (supportFragmentManager.findFragmentById(R.id.navigationFragment) as NavigationFragment).routeInfo =
                    route
            }
        }
    }

    private fun requestLastValidLocation(currentLocationCallback: (GeoCoordinates) -> Unit) {
        if (isPermissionNotGranted(Manifest.permission.ACCESS_FINE_LOCATION)) {
            requestPermission(Manifest.permission.ACCESS_FINE_LOCATION, REQUEST_CODE_PERMISSION_ACCESS_FINE_LOCATION)
            return
        }

        if (isGpsNotEnabled()) {
            if (isGooglePlayServicesAvailable()) {
                createGoogleApiLocationRequest(REQUEST_CODE_GOOGLE_API_CLIENT)
            } else {
                showGenericNoGpsDialog(REQUEST_CODE_SETTING_ACTIVITY)
            }
            return
        }

        getLastValidLocation(currentLocationCallback)
    }

    override fun onRequestPermissionsResult(requestCode: Int, permissions: Array<String>, grantResults: IntArray) {
        when (requestCode) {
            REQUEST_CODE_PERMISSION_ACCESS_FINE_LOCATION -> {
                if ((grantResults.isNotEmpty() && grantResults[0] == PackageManager.PERMISSION_GRANTED)) {
                    createRoutePlanAndComputeRoute()
                } else {
                    longToast("Sorry, location permission is needed!")
                    finish()
                }
            }
        }
    }

    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)

        when (requestCode) {
            REQUEST_CODE_SETTING_ACTIVITY, REQUEST_CODE_GOOGLE_API_CLIENT -> {
                if (isGpsEnabled()) {
                    createRoutePlanAndComputeRoute()
                } else {
                    longToast("GPS module is not enabled :(")
                    finish()
                }
            }
        }
    }
}
```

### Sample
* [SOURCE CODE][11]

***

## Navigation - Preview enabled

The most basic example with navigation preview mode enabled (the route demonstration is automatically started from the specific start position).
<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-android/screencasts/NAV_1_preview.gif" alt="Preview"></p>

### Code
Xml
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <fragment
        android:id="@+id/navigationFragment"
        class="com.sygic.maps.module.navigation.NavigationFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:sygic_navigation_previewMode="true" />

</FrameLayout>
```

Activity
```kotlin
class NavigationPreviewEnabledActivity : CommonSampleActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_navigation_preview_enabled)

        if (savedInstanceState == null) {
            computePrimaryRoute(SampleDemonstrationRoutePlan()) { route ->
                (supportFragmentManager.findFragmentById(R.id.navigationFragment) as NavigationFragment).routeInfo = route
            }
        }
    }
}
```

### Sample
* [SOURCE CODE][12]

***

## Navigation - Simplified signpost

The most basic example with **sygic_signpost_type** set to **simplified** and navigation preview mode enabled.
<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-android/screencasts/NAV_2_simplified_signpost.gif" alt="Preview"></p>

### Code
Xml
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <fragment
        android:id="@+id/navigationFragment"
        class="com.sygic.maps.module.navigation.NavigationFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:sygic_navigation_previewMode="true"
        app:sygic_signpost_type="simplified" />

</FrameLayout>
```

Activity
```kotlin
class NavigationSimplifiedSignpostActivity : CommonSampleActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_navigation_simplified_signpost)

        if (savedInstanceState == null) {
            computePrimaryRoute(SampleDemonstrationRoutePlan()) { route ->
                (supportFragmentManager.findFragmentById(R.id.navigationFragment) as NavigationFragment).routeInfo = route
            }
        }
    }
}
```

### Sample
* [SOURCE CODE][13]

***

## Navigation - Infobar custom click listener

...

***

[1]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/README.md
[2]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/uikit/views/src/main/res/values/styles.xml#L28
[3]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Signpost-View-Full
[4]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Signpost-View-Simplified
[5]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Simple-Lanes-View
[6]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Infobar
[7]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Route-Preview-Controls
[8]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Current-Speed-View
[9]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Speed-Limit-View
[10]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Action-Menu
[11]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/app/samples/src/main/java/com/sygic/samples/navigation/NavigationDefaultActivity.kt
[12]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/app/samples/src/main/java/com/sygic/samples/navigation/NavigationPreviewEnabledActivity.kt
[13]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/app/samples/src/main/java/com/sygic/samples/navigation/NavigationSimplifiedSignpostActivity.kt