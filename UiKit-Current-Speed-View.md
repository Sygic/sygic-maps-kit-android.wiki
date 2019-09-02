## Description

A **CurrentSpeedView** is designed to be used as an visual presentation component for the actual speed value. It contains two **TextView** for speed value and unit. It also includes a **SpeedProgressView** that can be controlled using the **setSpeedProgress** method.

The **CurrentSpeedView** design can be completely changed with the custom `currentSpeedViewStyle` or the attributes as `background`, `navigationTextColorPrimary` or `navigationTextColorSecondary` can be used.

**Note: This view uses the custom theme attribute, which needs to be defined. See: [Global theme attributes](#global-theme-attributes) section below.**

<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-android/images/current_speed_view.png" alt="CurrentSpeedView"></p>

## Usage

```xml
<com.sygic.maps.uikit.views.navigation.speed.CurrentSpeedView
    android:id="@+id/currentSpeedView"
    android:layout_width="56dp"
    android:layout_height="56dp"
    app:isSpeeding="@{currentSpeedViewModel.speeding}"
    app:speedProgress="@{currentSpeedViewModel.speedProgress}"
    app:speedUnit="@{currentSpeedViewModel.speedUnit}"
    app:speedValue="@{currentSpeedViewModel.speedValue}" />
```

## Style

```xml
<style name="AppTheme" parent="Theme.AppCompat.DayNight">
    <item name="currentSpeedViewStyle">@style/CustomCurrentSpeedViewStyle</item>
</style>

<style name="CustomCurrentSpeedViewStyle">
    <item name="android:background">@drawable/bg_current_speed_view</item>
    <item name="android:elevation">6dp</item>
    <item name="android:layout_margin">16dp</item>
</style>
```

## Global theme attributes:

```xml
<!-- Note: this colors needs to be defined in your theme or you can inherit from our predefined theme "Theme.Sygic..." instead.-->
<item name="navigationTextColorPrimary">#000</item>
<item name="navigationTextColorSecondary">#252a3f</item>
```