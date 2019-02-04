## Description

A **CompassView** is a simple view using virtual needle to point to the geographic north relatively to the map rotation. The view can be simply controlled with the standard **setRotation** method.

<p align="center"><img src="https://raw.githubusercontent.com/Sygic/sygic-maps-kit-android/develop/assets/images/uikit/compass.png" alt="Compass"></p>

## Usage

```xml
<com.sygic.ui.view.compass.CompassView
    android:id="@+id/compassView"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:onClick="@{() -> compassViewModel.onClick()}"
    android:rotation="@{safeUnbox(compassViewModel.rotation)}"
    app:hideCompassIfNorthUpAllowed="false"
    tools:rotation="45"
    tools:visibility="visible" />
```

## Style

```xml
<style name="AppTheme" parent="Theme.AppCompat.DayNight">
    <item name="compassStyle">@style/CustomCompassStyle</item>
</style>

<style name="CustomCompassStyle">
    <item name="android:tint">#0080ff</item> <!-- Used for Compass nicks only -->
    <item name="android:background">@drawable/compass_background</item>
    <item name="android:elevation">4dp</item>
</style>
```

Global theme attributes:

```xml
<item name="colorAccent">#0080ff</item> <!-- Used for Compass nicks -->
```