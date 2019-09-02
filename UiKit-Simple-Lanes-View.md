## Description

A **SimpleLanesView** displays actual lanes on the road in front of the vehicle as arrows and highlights those which follows the direction of the current route.

**Note: This view uses the custom theme attribute, which needs to be defined. See: [Global theme attributes](#global-theme-attributes) section below.**

<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-android/images/simple_lanes_view.png" alt="SimpleLanesView"></p>

## Usage

```xml
<com.sygic.maps.uikit.views.navigation.lanes.SimpleLanesView
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:lanes="@{lanesViewModel.lanes}" />
```

## Style

```xml
<style name="AppTheme" parent="Theme.AppCompat.DayNight">
    <item name="lanesViewStyle">@style/CustomLanesViewStyle</item>
</style>

<style name="CustomLanesViewStyle">
    <item name="android:background">@drawable/bg_signpost_rounded</item>
    <item name="android:layout_margin">16dp</item>
</style>
```

## Global theme attributes:

```xml
<!-- Note: this color needs to be defined in your theme or you can inherit from our predefined theme "Theme.Sygic..." instead.-->
<item name="navigationTextColorTertiary">#FFF</item>
```