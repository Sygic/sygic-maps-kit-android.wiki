## Description

A **FullSignpostView** can be used as an visual presentation component for the navigation Signpost or Direction. It contains `distanceTextView`, `primaryDirectionImageView`, `instructionTextView` , [RoadSignsView], `pictogramImageView`, `secondaryDirectionTextView` and `secondaryDirectionImageView`.

**Note: This view uses the custom theme attribute, which needs to be defined. See: [Global theme attributes](#global-theme-attributes) section below.**

<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-android/images/full_signpost_view.png" alt="FullSignpostView"></p>

## Usage

```xml
<com.sygic.maps.uikit.views.navigation.signpost.FullSignpostView
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:distance="@{signpostViewModel.distance}"
    app:instructionText="@{signpostViewModel.instructionText}"
    app:pictogram="@{signpostViewModel.pictogram}"
    app:primaryDirection="@{signpostViewModel.primaryDirection}"
    app:roadSigns="@{signpostViewModel.roadSigns}"
    app:secondaryDirection="@{signpostViewModel.secondaryDirection}"
    app:secondaryDirectionContainerVisible="@{safeUnbox(signpostViewModel.secondaryDirectionContainerVisible)}"
    app:secondaryDirectionText="@{signpostViewModel.secondaryDirectionText}" />
```

## Style

```xml
<style name="AppTheme" parent="Theme.AppCompat.DayNight">
    <item name="signpostViewStyle">@style/CustomSygicSignpostViewStyle</item>
</style>

<style name="CustomSygicSignpostViewStyle">
    <item name="android:background">@drawable/bg_signpost_rounded</item>
    <item name="android:layout_margin">16dp</item>
</style>
```

## Global theme attributes:

```xml
<!-- Note: this color needs to be defined in your theme or you can inherit from our predefined theme "Theme.Sygic..." instead.-->
<item name="navigationTextColorTertiary">#FFF</item>
```