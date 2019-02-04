## Description

A **PositionLockFab** can be used for a visual representation of the camera movement and rotation mode. The view can be simply controlled with the **setState** method. The default state is **LockState.UNLOCKED**.

<p align="center"><img src="https://raw.githubusercontent.com/Sygic/sygic-maps-kit-android/develop/assets/images/uikit/position_lock_fab.png" alt="PositionLockFab"></p>

## Usage

```xml
<com.sygic.ui.view.positionlockfab.PositionLockFab
    android:id="@+id/positionLockFab"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:onClick="@{() -> positionLockFabViewModel.onClick()}"
    app:state="@{safeUnbox(positionLockFabViewModel.currentState)}" />
```

## Style

```xml
<style name="AppTheme" parent="Theme.AppCompat.DayNight">
    <item name="positionLockFabStyle">@style/CustomPositionLockFabStyle</item>
</style>

<style name="CustomPositionLockFabStyle">
    <item name="android:tint">#0080ff</item>
    <item name="android:backgroundTint">#f5f8ff</item>
</style>
```

Global theme attributes:

```xml
<item name="colorAccent">#0080ff</item>
<item name="colorBackground">#f5f8ff</item>
```