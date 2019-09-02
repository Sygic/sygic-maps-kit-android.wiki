## Description

A **ActionMenuBottomDialogFragment** is a custom version of the **DialogFragment** that shows a bottom sheet using custom **BottomSheetDialog** instead of a floating dialog. It allows you to simply add **ActionMenuItem's** and set the **ActionMenuItemClickListener**.

Content colors can be changed with the standard `colorBackground`, `textColorPrimary`, `textColorSecondary` attribute or directly inside the **ActionMenuItem**.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-android/images/action_menu.png" alt="ActionMenuBottomDialogFragment"></p>

## Usage

```kotlin
val dialog = ActionMenuBottomDialogFragment.newInstance(actionMenuData)
dialog.setListener(viewModel.actionMenuItemClickListener)
dialog.show(fragmentManager, ActionMenuBottomDialogFragment.TAG)
```

## Global theme attributes

```xml
<item name="colorBackground">#fff</item> <!-- Used as menu background color -->
<item name="textColorPrimary">#212121</item> <!-- Used as item text color -->
<item name="textColorSecondary">#757575</item> <!-- Used as menu title text color -->
<item name="colorAccent">#0080ff</item> <!-- Used as item icon tint color -->
```