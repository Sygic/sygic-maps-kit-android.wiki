**Specialized module** for simple implementation of **Navigation** functionality ... TODO

Before you start, please use [README][1] to learn how to integrate this module into your project.

**NOTE:** This module uses custom global theme attributes. Please [define them first][2] or use/extend our predefined theme! (**otherwise, the app will crash :(** )

## Navigation - Default

The most basic example. It shows the Navigation module with **zero lines** of configuration.

***

## Navigation - Preview enabled

The most basic example with navigation preview mode enabled.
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
* [SOURCE CODE][6]

***

## Navigation - Simplified signpost

...

***

## Navigation - Infobar custom click listener

...

***

[1]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/README.md
[2]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/uikit/views/src/main/res/values/styles.xml#L28
[3]: TODO
[4]: TODO
[5]: TODO
[6]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/app/samples/src/main/java/com/sygic/samples/navigation/NavigationPreviewEnabledActivity.kt