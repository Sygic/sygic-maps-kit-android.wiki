## Description

A **PoiDetailBottomDialogFragment** is a custom version of the **DialogFragment** that shows a bottom sheet using custom **BottomSheetDialog** instead of a floating dialog. It can be used for a visual representation of the **PoiData** object. You can register an **DialogFragmentListener** using **setListener** method. Then you will be notified when dialog is dismissed.

<p align="center"><img src="https://raw.githubusercontent.com/Sygic/sygic-maps-kit-android/develop/assets/images/uikit/poi_detail.png" alt="PoiDetail"></p>

## Usage

```kotlin
val dialog = PoiDetailBottomDialogFragment.newInstance(poiData)
dialog.setListener(viewModel.dialogFragmentListener)
dialog.show(fragmentManager, PoiDetailBottomDialogFragment.TAG)
```

## Global theme attributes

```xml
<item name="colorBackground">#fff</item> <!-- Used as background color -->
<item name="textColorPrimary">#212121</item> <!-- Used as title text color -->
<item name="textColorSecondary">#757575</item> <!-- Used as subtitle text color -->
<item name="colorAccent">#0080ff</item> <!-- Used as tint attribute -->
```