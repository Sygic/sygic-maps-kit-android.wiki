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

This sample interactively demonstrate all available map selection modes.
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
        app:sygic_map_selectionMode="full" />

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

<img align="left" src="https://github.com/Sygic/sygic-maps-kit-android/blob/develop/assets/screencasts/BM_4_markers.gif">
Description goes here

<br clear="all">

## Browse Map - DetailsView

todo 

## Browse Map - Click listener

<img align="left" src="https://github.com/Sygic/sygic-maps-kit-android/blob/develop/assets/screencasts/BM_5_click_listener.gif">
Description goes here

<br clear="all">

## Browse Map - Themes

<img align="left" src="https://github.com/Sygic/sygic-maps-kit-android/blob/develop/assets/screencasts/BM_6_themes.gif">
Description goes here

<br clear="all">

[1]: https://github.com/Sygic/sygic-maps-kit-android/blob/develop/README.md
[2]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Compass
[3]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-PositionLockFab
[4]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-ZoomControls
[5]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-PoiDetail
[6]: https://github.com/Sygic/sygic-maps-kit-android/tree/develop/app/samples/sample-browsemap-def
[7]: https://github.com/Sygic/sygic-maps-kit-android/tree/develop/app/samples/sample-browsemap-full
[8]: https://github.com/Sygic/sygic-maps-kit-android/tree/develop/app/samples/sample-browsemap-modes