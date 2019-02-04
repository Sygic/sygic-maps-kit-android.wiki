## Description

A **ZoomControlsMenu** can be used to control camera zoom level or camera projection. The view state can be simply controlled with the **toggleMenu** or alternatively with **open**/**close** method. The default state is **closed (collapsed)**. You can register an **InteractionListener** using **setInteractionListener** method. Then you will be notified when something interesting happens to the **ZoomControlsMenu** or it internal buttons. For example, you will be notified when the menu state has been changed (**InteractionListener.onMenuOpened**) or when a **ZoomInButton**/**ZoomOutButton**/**MapViewModeButton** has been clicked.

<p align="center"><img src="https://raw.githubusercontent.com/Sygic/sygic-maps-kit-android/develop/assets/images/uikit/zoom_controls.png" alt="ZoomControls"></p>

## Usage

```xml
<com.sygic.ui.view.zoomcontrols.ZoomControlsMenu
    android:id="@+id/zoomControlsMenu"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:interactionListener="@{zoomControlsViewModel}"
    app:tiltType="@{safeUnbox(zoomControlsViewModel.tiltType)}" />
```

## Style

```xml
<style name="AppTheme" parent="Theme.AppCompat.DayNight">
    <item name="zoomControlsMenuStyle">@style/CustomZoomControlsMenuStyle</item>
</style>

<style name="CustomZoomControlsMenuStyle">
    <item name="android:tint">#0080ff</item>
    <item name="android:background">@drawable/zoom_controls_background</item>
    <item name="android:elevation">4dp</item>
</style>
```

Global theme attributes:

```xml
<item name="colorAccent">#0080ff</item> <!-- Used as tint attribute, if not defined -->
```