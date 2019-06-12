## Description

A **SearchToolbar** can be used as an input component to the search screen. It contains **EditText** input field, state switcher (**MAGNIFIER** or **PROGRESSBAR**) and clear **Button**.

<p align="center"><img src="https://raw.githubusercontent.com/Sygic/sygic-maps-kit-android/master/assets/images/uikit/search_toolbar.png" alt="SearchToolbar"></p>

## Usage

```xml
<com.sygic.maps.uikit.views.searchtoolbar.SearchToolbar
    android:id="@+id/searchToolbar"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="8dp"
    android:text="@={searchToolbarViewModel.inputText}"
    app:focused="@{safeUnbox(searchToolbarViewModel.searchToolbarFocused)}"
    app:iconStateSwitcherIndex="@{safeUnbox(searchToolbarViewModel.iconStateSwitcherIndex)}"
    app:onClearButtonClickListener="@{() -> searchToolbarViewModel.onClearButtonClick()}"
    app:onEditorActionListener="@{(v, actionId, event) -> searchToolbarViewModel.onEditorActionEvent(actionId)}" />
```

## Style

```xml
<style name="AppTheme" parent="Theme.AppCompat.DayNight">
    <item name="searchToolbarStyle">@style/CustomSearchToolbarStyle</item>
</style>

<style name="CustomSearchToolbarStyle">
    <item name="searchIcon">@drawable/ic_search</item>
    <item name="clearButtonIcon">@drawable/ic_close</item>
</style>
```

Global theme attributes:

```xml
<item name="colorBackground">#fff</item> <!-- Used as background color -->
<item name="textColorPrimary">#212121</item> <!-- Used as input text color -->
<item name="textColorSecondary">#757575</item> <!-- Used as hint text color and clear button tint color -->
```