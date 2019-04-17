**Base module** including Map, [Compass][2], [PositionLockFab][3], [ZoomControls][4] and [PoiDetail][5]. Every feature is **customizable** by end developer (can be turned **on/off** or **styled**).

Before you start, please use [README][1] to learn how to integrate this module into your project.

## Browse Map - Default

The most basic example. It shows the Browse Map module with zero line of configuration.
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/develop/assets/screencasts/BM_0_def.gif" alt="Preview"></p>

### Code
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <fragment
        android:id="@+id/browseMapFragment"
        class="com.sygic.modules.browsemap.BrowseMapFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</FrameLayout>
```

or runtime:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    ...

    val browseMapFragment = BrowseMapFragment()
    browseMapFragment.compassEnabled = false
    browseMapFragment.mapSelectionMode = MapSelectionMode.MARKERS_ONLY
    supportFragmentManager.beginTransaction().replace(R.id.container, browseMapFragment).commit()
}
```

### Sample
* [SOURCE CODE][6]

***

## Browse Map - Full

It shows the Browse Map module with all available configuration attributes.
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/develop/assets/screencasts/BM_1_full.gif" alt="Preview"></p>

### Code
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <fragment
        android:id="@+id/browseMapFragment"
        class="com.sygic.modules.browsemap.BrowseMapFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:sygic_gl_surfaceType="SURFACE_VIEW"
        app:sygic_compass_enabled="true"
        app:sygic_compass_hideIfNorthUp="false"
        app:sygic_map_centerX="0.5"
        app:sygic_map_centerY="0.5"
        app:sygic_map_latitude="48.145764"
        app:sygic_map_longitude="17.126015"
        app:sygic_map_movementMode="followGpsPosition"
        app:sygic_map_rotation="90"
        app:sygic_map_rotationMode="free"
        app:sygic_map_selectionMode="full"
        app:sygic_map_tilt="44"
        app:sygic_map_zoom="16"
        app:sygic_positionOnMap_enabled="true"
        app:sygic_positionLockFab_enabled="true"
        app:sygic_zoomControls_enabled="true" />

</FrameLayout>
```

* All available Enum attributes
  * **sygic_gl_surfaceType** -> SURFACE_VIEW / TEXTURE_VIEW
  * **sygic_map_rotationMode** -> free / northUp / attitude / vehicle
  * **sygic_map_movementMode** -> free / followGpsPosition / followGpsPositionWithAutoZoom
  * **sygic_map_selectionMode** -> none / markersOnly / full

### Sample
* [SOURCE CODE][7]

***

## Browse Map - Modes

This sample interactively demonstrate all available map selection modes. The default mode is markersOnly.
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/develop/assets/screencasts/BM_3_modes.gif" alt="Preview"></p>

### Code
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <fragment
        android:id="@+id/browseMapFragment"
        class="com.sygic.modules.browsemap.BrowseMapFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:sygic_map_selectionMode="none" />

</FrameLayout>
```

* Selection Modes:
  * **none**
  * **markersOnly**
  * **full**

### Sample
* [SOURCE CODE][8]

***

## Browse Map - Markers

This sample allows you to add own map Marker(s) with multiple available methods.
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/develop/assets/screencasts/BM_4_markers.gif" alt="Preview"></p>

### Code
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    ...

    val markerFromBuilder = MapMarker.at(48.130550, 17.173795)
        .withPayload(BasicData("Marker created by Builder (default icon)"))
        .build()

    val markerFromBuilderWithCustomIcon = MapMarker.at(48.127531, 17.076463)
        .withPayload(BasicData("Marker created by Builder (custom icon)", "And with stunning description :-D"))
        .withIcon(R.drawable.ic_android)
        .build()

    val browseMapFragment = supportFragmentManager.findFragmentById(R.id.browseMapFragment) as BrowseMapFragment
    browseMapFragment.addMapMarkers(
        listOf(
            MapMarker.at(48.143489, 17.150560).build(),
            MapMarker.at(48.162805, 17.101621).build(),
            MapMarker.at(48.165561, 17.139550).build(),
            MapMarker.at(48.155028, 17.155674).build(),
            MapMarker.at(48.141797, 17.097001).build(),
            MapMarker.at(48.134756, 17.127729).build(),
            markerFromBuilder,
            markerFromBuilderWithCustomIcon,
            MapMarker.at(48.144921, 17.114853)
                .withIcon(DrawableFactory(R.drawable.ic_favorite))
                .build()
        )
    )
}
```

### Sample
* [SOURCE CODE][9]

***

## Browse Map - Details View

This sample allows you to set the custom **DetailsViewFactory** as replacement for the default **PoiDetailBottomDialogFragment**. After the click on some point, the details will be shown in your custom layout, defined by this factory (**note:** if you set your own **onMapClickListener** and handle click by yourself, this factory won't be used).
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/develop/assets/screencasts/BM_7_details_view.gif" alt="Preview"></p>

### Code

custom layout:
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="?android:attr/colorBackground"
    android:orientation="horizontal"
    android:padding="4dp">

    <ImageView
        android:id="@+id/icon"
        android:layout_width="32dp"
        android:layout_height="32dp"
        android:layout_gravity="center"
        android:contentDescription="@string/place_info_description"
        android:src="@drawable/ic_beenhere"/>

    <TextView
        android:id="@+id/title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_vertical"
        android:layout_marginStart="4dp"
        tools:text="Globe" />

</LinearLayout>
```

custom factory:
```kotlin
class CustomDetailsViewFactory() : DetailsViewFactory() {

    override fun getDetailsView(inflater: LayoutInflater, container: ViewGroup, data: ViewObjectData): View {
        val root = inflater.inflate(R.layout.layout_info_window, container, false)

        //fill layout with data from marker's Data
        data.payload.let { payload: Parcelable ->
            when (payload ) {
                is BasicData -> {
                    payload.title.let {
                        root.findViewById<TextView>(R.id.title).text =
                            if (!it.isEmpty()) it else data.position.getFormattedLocation()
                    }
                    payload.description.let { description ->
                        if (description.isEmpty()) {
                            root.findViewById<TextView>(R.id.snippet).visibility = View.GONE
                        } else {
                            root.findViewById<TextView>(R.id.snippet).text = description
                        }
                    }
                }
                else -> root.findViewById<TextView>(R.id.title).text = data.position.getFormattedLocation()
            }
        }

        return root
    }

    override fun getYOffset() = 10f

    private constructor(parcel: Parcel) : this()

    override fun writeToParcel(parcel: Parcel, flags: Int) {}

    override fun describeContents() = 0

    companion object CREATOR : Parcelable.Creator<CustomDetailsViewFactory> {
        override fun createFromParcel(parcel: Parcel): CustomDetailsViewFactory {
            return CustomDetailsViewFactory(parcel)
        }

        override fun newArray(size: Int): Array<CustomDetailsViewFactory?> {
            return arrayOfNulls(size)
        }
    }
}
```

usage:
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    ...

    val browseMapFragment = supportFragmentManager.findFragmentById(R.id.browseMapFragment) as BrowseMapFragment
    browseMapFragment.setDetailsViewFactory(CustomDetailsViewFactory())
}
```

### Sample
* [SOURCE CODE][10]

*** 

## Browse Map - Click listener

This sample allows you to set the custom **OnMapClickListener**. You will receive all data from map click event based on actual **MapSelectionMode**. If you return **true** (handled), the default **PoiDetailBottomDialogFragment** or **DetailsViewFactory** will not be shown.
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/develop/assets/screencasts/BM_5_click_listener.gif" alt="Preview"></p>

### Code
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    ...

    val markerFromBuilder = MapMarker
        .from(48.146514, 17.124175)
        .payload(CustomDataPayload("This is my custom payload"))
        .build()

    val browseMapFragment = supportFragmentManager.findFragmentById(R.id.browseMapFragment) as BrowseMapFragment
    browseMapFragment.addMapMarker(markerFromBuilder)
        browseMapFragment.setOnMapClickListener(object : OnMapClickListener {
        override fun onMapClick() {
            // Remove MapMarker from the map and/or start the progress bar here
        }

        override fun onMapDataReceived(data: ViewObjectData): Boolean {
            // Add MapMarker to the map and/or stop the progress bar here
            data.payload.let { payload ->
                when (payload) {
                    is CustomDataPayload -> {
                        // Note: This is my custom payload
                        Toast.makeText(this@BrowseMapClickListenerActivity, payload.customString, Toast.LENGTH_LONG).show()
                    }
                    else -> Toast.makeText(this@BrowseMapClickListenerActivity, payload.toString(), Toast.LENGTH_LONG).show()
                }
            }
            return true
        }
    })
}
```

### Sample
* [SOURCE CODE][11]

***

## Browse Map - Themes

In this example you can see a different theme applied to all UI elements with few lines of code. For each individual component customization, please look to the UiKit [documentation][13].
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/develop/assets/screencasts/BM_6_themes.gif" alt="Preview"></p>

### Code
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.sygic.samples">

    <application>
        <activity
            android:name=".BrowseMapDefaultActivity"
            android:label="@string/browse_map_default"
            android:theme="@style/Theme.Sygic.Colored"/>
    </application>

</manifest>
```

and

```xml
<style name="Theme.Sygic.Colored" parent="Theme.AppCompat.DayNight">
    <item name="colorPrimary">@color/orange</item>
    <item name="colorPrimaryDark">@color/cinnabar</item>
    <item name="colorAccent">@color/fruit_salad</item>

    <item name="android:colorBackground">@color/mine_shaft</item>
    <item name="android:textColorPrimary">@color/mystic</item>
    <item name="android:textColorSecondary">@color/botticelli</item>

    <item name="sygicMapSkin">"night"</item>
</style>
```

### Sample
* [SOURCE CODE][12]

[1]: https://github.com/Sygic/sygic-maps-kit-android/blob/develop/README.md
[2]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Compass
[3]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-PositionLockFab
[4]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-ZoomControls
[5]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-PoiDetail
[6]: https://github.com/Sygic/sygic-maps-kit-android/tree/develop/app/samples/sample-browsemap-def
[7]: https://github.com/Sygic/sygic-maps-kit-android/tree/develop/app/samples/sample-browsemap-full
[8]: https://github.com/Sygic/sygic-maps-kit-android/tree/develop/app/samples/sample-browsemap-modes
[9]: https://github.com/Sygic/sygic-maps-kit-android/tree/develop/app/samples/sample-browsemap-markers
[10]: https://github.com/Sygic/sygic-maps-kit-android/tree/develop/app/samples/sample-browsemap-details-window
[11]: https://github.com/Sygic/sygic-maps-kit-android/tree/develop/app/samples/sample-browsemap-click-listener
[12]: https://github.com/Sygic/sygic-maps-kit-android/tree/develop/app/samples/sample-browsemap-themes
[13]: https://github.com/Sygic/sygic-maps-kit-android/wiki#uikit-components