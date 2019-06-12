## Description

A **SearchResultList** can be used as an visual presentation component for the search result items. It contains **EmptyRecyclerView** and pre-customized **AdvanceInfoView** component.

The **SearchResultList** item layout can be completely changed with the custom **searchResultListStyle** (the **_itemLayoutId_** attribute). Note, the custom item layout provided by **itemLayoutId** need to have
the _searchItemIcon_ (**ImageView**), _searchItemIconRing_ (**ImageView**), _searchItemTitle_ (**TextView**) and _searchItemSubtitle_ (**TextView**) identifiers. Or you can extend the **SearchResultListAdapter** and provide your custom **ResultListAdapter** with your custom ViewHolder logic (see **setAdapter** method and **SearchResultListAdapter** implementation).

<p align="center"><img src="https://raw.githubusercontent.com/Sygic/sygic-maps-kit-android/master/assets/images/uikit/search_result_list.png" alt="SearchResultList"></p>

## Usage

```xml
<com.sygic.maps.uikit.views.searchresultlist.SearchResultList
    android:id="@+id/searchResultList"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_marginTop="8dp"
    app:adapter="@{searchResultListViewModel.activeAdapter}"
    app:errorViewSwitcherIndex="@{safeUnbox(searchResultListViewModel.errorViewSwitcherIndex)}"
    app:onErrorViewWithActionListener="@{() -> searchToolbarViewModel.retrySearch()}"
    app:onScrollListener="@{searchResultListViewModel.onScrollListener}" />
```

## Style

```xml
<style name="AppTheme" parent="Theme.AppCompat.DayNight">
    <item name="searchResultListStyle">@style/CustomSearchResultListStyle</item>
</style>

<style name="CustomSearchResultListStyle">
    <item name="itemLayoutId">@layout/layout_custom_search_item_result</item>
</style>
```

Global theme attributes:

```xml
<item name="colorBackground">#fff</item> <!-- Used as item background color -->
<item name="textColorPrimary">#212121</item> <!-- Used as item title text color -->
<item name="textColorSecondary">#757575</item> <!-- Used as item subtitle text color -->
```