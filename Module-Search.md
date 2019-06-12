**Specialized module** for simple implementation of **Search** functionality including [SearchToolbar][2] and [SearchResultList][3] component. Every feature is **customizable** by end developer (can be turned **on/off** or **styled**).

Before you start, please use [README][1] to learn how to integrate this module into your project.

## Search - Default

The most basic example. It shows the Search module with zero lines of configuration.
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/master/assets/screencasts/S_0_def.gif" alt="Preview"></p>

### Code
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <fragment
        android:id="@+id/searchFragment"
        class="com.sygic.maps.module.search.SearchFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</FrameLayout>
```

or runtime:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    ...

    val searchFragment = SearchFragment()
    searchFragment.maxResultsCount = 20
    searchFragment.searchLocation = GeoCoordinates(48.145900, 17.126851)
    supportFragmentManager.beginTransaction().replace(R.id.container, searchFragment).commit()
}
```

### Sample
* [SOURCE CODE][4]

***

## Search - From Browse Map 

It shows the Search module integrated into the Browse Map module. Setting TODO!!!!!!!
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/master/assets/screencasts/S_1_from_BM.gif" alt="Preview"></p>

***

## Search - From Browse Map with Pins

It shows the Search module integrated into the Browse Map module with pins added after a search result is confirmed.
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/master/assets/screencasts/S_2_from_BM_pins.gif" alt="Preview"></p>

***

## Search - Pre-filled input

The same as the default example, but with a pre-filled search input field.
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/master/assets/screencasts/S_3_prefilled.gif" alt="Preview"></p>

### Code
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <fragment
        android:id="@+id/searchFragment"
        class="com.sygic.maps.module.search.SearchFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:sygic_initial_search_input="London Eye" />

</FrameLayout>
```

or runtime:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    ...

    val searchFragment = SearchFragment()
    searchFragment.searchInput = "London Eye"
    supportFragmentManager.beginTransaction().replace(R.id.container, searchFragment).commit()
}
```

### Sample
* [SOURCE CODE][7]

[1]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/README.md
[2]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Search-Toolbar
[3]: https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Search-Result-List
[4]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/app/samples/src/main/java/com/sygic/samples/search/SearchDefaultActivity.kt
[5]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/app/samples/src/main/java/com/sygic/samples/search/SearchFromBrowseMapActivity.kt
[6]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/app/samples/src/main/java/com/sygic/samples/search/SearchFromBrowseMapWithPinsActivity.kt
[7]: https://github.com/Sygic/sygic-maps-kit-android/blob/master/app/samples/src/main/java/com/sygic/samples/search/SearchPreFilledInputActivity.kt