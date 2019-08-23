## Description

A **RoutePreviewControls** can be used to control the route preview process. The RoutePreviewControls view has three predefined control buttons of which one (play/pause) is multi-state. Play/pause, speed and also stop button have common View.OnClickListener callback. Play/pause button state can be controlled with the **setPlayPauseButtonState** method and observed with the **OnPlayPauseStateChangedListener**.

**Note: This view uses the custom theme attribute, which needs to be defined. See: [Global theme attributes](#global-theme-attributes) section below.**

<p align="center"><img src="https://raw.githubusercontent.com/Sygic/sygic-maps-kit-android/master/assets/images/uikit/route_preview_controls.png" alt="RoutePreviewControls"></p>

## Usage

```xml
<com.sygic.maps.uikit.views.navigation.preview.RoutePreviewControls
    android:id="@+id/routePreviewControls"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:onPlayPauseButtonClickListener="@{() -> routePreviewControlsViewModel.onPlayPauseButtonClick()}"
    app:onSpeedButtonClickListener="@{() -> routePreviewControlsViewModel.onSpeedButtonClick()}"
    app:onStopButtonClickListener="@{() -> routePreviewControlsViewModel.onStopButtonClick()}"
    app:playPauseButtonState="@{routePreviewControlsViewModel.playPauseButtonState}" />
```

## Style

```xml
<style name="AppTheme" parent="Theme.AppCompat.DayNight">
    <item name="routePreviewControlsStyle">@style/CustomRoutePreviewControlsStyle</item>
</style>

<style name="CustomRoutePreviewControlsStyle">
    <item name="android:background">@drawable/bg_navigation_rounded</item>
    <item name="android:layout_margin">16dp</item>
    <item name="android:elevation">6dp</item>
</style>
```

## Global theme attributes:

```xml
<!-- Note: this color needs to be defined in your theme or you can inherit from our predefined theme "Theme.Sygic..." instead.-->
<item name="navigationTextColorPrimary">#000</item>
```