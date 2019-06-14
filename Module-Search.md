**Specialized module** for simple implementation of **Search** functionality including [SearchToolbar][2] and [SearchResultList][3] component. Every feature is **customizable** by end developer (can be turned **on/off** or **styled**).

Before you start, please use [README][1] to learn how to integrate this module into your project.

## Search - Default

The most basic example. It shows the Search module with **zero lines** of configuration.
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

It shows the Search module integrated into the Browse Map module. Note: setting up the **SearchModuleConnectionProvider** will automatically display the SearchFab button into the Browse Map fragment.
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/master/assets/screencasts/S_1_from_BM.gif" alt="Preview"></p>

### Code
Xml
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/fragmentContainer"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

Activity
```kotlin
class SearchFromBrowseMapActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_search_from_browse_map)

        val viewModel = ViewModelProviders.of(this).get(SearchFromBrowseMapActivityViewModel::class.java).apply {
            this.showToastObservable.observe(
                this@SearchFromBrowseMapActivity,
                Observer<String> { longToast(it) })
        }

        if (savedInstanceState == null) {
            setFragmentModuleConnection(
                placeBrowseMapFragment(11F, GeoCoordinates(48.145764, 17.126015)), viewModel
            )
        } else {
            setFragmentModuleConnection(
                supportFragmentManager.findFragmentByTag(BROWSE_MAP_FRAGMENT_TAG) as BrowseMapFragment, viewModel
            )
        }
    }

    // Note: You can also create this Fragment just like in other examples directly in an XML layout file, but
    // performance or other issues may occur (https://stackoverflow.com/a/14810676/3796931).
    private fun placeBrowseMapFragment(zoomLevel: Float, position: GeoCoordinates) =
        BrowseMapFragment().apply {
            cameraDataModel.zoomLevel = zoomLevel
            cameraDataModel.position = position
        }.also {
            supportFragmentManager
                ?.beginTransaction()
                ?.replace(R.id.fragmentContainer, it, BROWSE_MAP_FRAGMENT_TAG)
                ?.commit()
        }

    private fun setFragmentModuleConnection(
        fragment: BrowseMapFragment,
        moduleConnectionProvider: ModuleConnectionProvider
    ) = fragment.setSearchConnectionProvider(moduleConnectionProvider)
}
```

ViewModel
```kotlin
class SearchFromBrowseMapActivityViewModel : ViewModel(), ModuleConnectionProvider {

    val showToastObservable: LiveData<String> = SingleLiveEvent()

    private val callback: ((searchResultList: List<SearchResult>) -> Unit) = { searchResultList ->
        searchResultList.forEach { searchResult ->
            when (searchResult) {
                is MapSearchResult -> {
                    searchResult.loadDetails(Search.SearchDetailListener { mapSearchDetail, state ->
                        if (state == SearchResult.ResultState.Success) {
                            when (mapSearchDetail) {
                                is DetailStreet -> showToast("[DetailStreet] $mapSearchDetail")
                                is DetailCountry -> showToast("[DetailCountry] $mapSearchDetail")
                                is DetailAddressPoint -> showToast("[DetailAddressPoint] $mapSearchDetail")
                                is DetailPostalAddress -> showToast("[DetailPostalAddress] $mapSearchDetail")
                                is DetailPostal -> showToast("[DetailPostal] CityNames: ${mapSearchDetail.cityNames}")
                                is DetailCity -> showToast("[DetailCity] Is capital: ${mapSearchDetail.isCapital}, Population: ${mapSearchDetail.population}")
                                is DetailPoiCategoryGroup -> showToast("[DetailPoiCategoryGroup] PoiList: ${mapSearchDetail.poiList}")
                                is DetailPoiCategory -> showToast("[DetailPoiCategory] PoiList: ${mapSearchDetail.poiList}")
                                is DetailPoi -> showToast("[DetailPoi] Name: ${mapSearchDetail.name}, Category: ${mapSearchDetail.categoryId}, Group: ${mapSearchDetail.groupId}")
                                else -> showToast(mapSearchDetail.toString())
                            }
                        } else {
                            showToast("Something went wrong :( (error: $state)")
                        }
                    })
                }
                else -> showToast("[SearchResult] $searchResult")
            }
        }
    }

    override val fragment: Fragment
        get() {
            val searchFragment = SearchFragment()
            searchFragment.setResultCallback(callback)
            return searchFragment
        }

    private fun showToast(string: String) {
        showToastObservable.asSingleEvent().value = string
    }
}
```

### Sample
* [SOURCE CODE][5]

***

## Search - From Browse Map with Pins

It shows the Search module integrated into the Browse Map module with pins added after a search result is confirmed. Note: setting up the **SearchModuleConnectionProvider** will automatically display the SearchFab button into the Browse Map fragment.
<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-android/blob/master/assets/screencasts/S_2_from_BM_pins.gif" alt="Preview"></p>

### Code
Xml
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/fragmentContainer"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

Activity
```kotlin
class SearchFromBrowseMapWithPinsActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_search_from_browse_map_pins)

        val viewModel =
            ViewModelProviders.of(this).get(SearchFromBrowseMapWitchPinsActivityViewModel::class.java).apply {
                this.addMapMarkerObservable.observe(
                    this@SearchFromBrowseMapWithPinsActivity,
                    Observer<MapMarker> { addMapMarker(it) })
                this.removeAllMapMarkersObservable.observe(
                    this@SearchFromBrowseMapWithPinsActivity,
                    Observer<Any> { removeAllMapMarkers() })
                this.setCameraPositionObservable.observe(
                    this@SearchFromBrowseMapWithPinsActivity,
                    Observer<GeoCoordinates> { setCameraPosition(it) })
                this.setCameraRectangleObservable.observe(
                    this@SearchFromBrowseMapWithPinsActivity,
                    Observer<MapRectangle> { setCameraRectangle(it) })
                this.setCameraZoomLevelObservable.observe(
                    this@SearchFromBrowseMapWithPinsActivity,
                    Observer<Float> { setCameraZoomLevel(it) })
            }

        if (savedInstanceState == null) {
            setFragmentModuleConnection(placeBrowseMapFragment(2F), viewModel)
        } else {
            setFragmentModuleConnection(
                supportFragmentManager.findFragmentByTag(BROWSE_MAP_FRAGMENT_TAG) as BrowseMapFragment, viewModel
            )
        }
    }

    // Note: You can also create this Fragment just like in other examples directly in an XML layout file, but
    // performance or other issues may occur (https://stackoverflow.com/a/14810676/3796931).
    private fun placeBrowseMapFragment(zoomLevel: Float) =
        BrowseMapFragment().apply {
            cameraDataModel.zoomLevel = zoomLevel
        }.also {
            supportFragmentManager
                ?.beginTransaction()
                ?.replace(R.id.fragmentContainer, it, BROWSE_MAP_FRAGMENT_TAG)
                ?.commit()
        }

    private fun setFragmentModuleConnection(
        fragment: BrowseMapFragment,
        moduleConnectionProvider: ModuleConnectionProvider
    ) = fragment.setSearchConnectionProvider(moduleConnectionProvider)

    private fun addMapMarker(mapMarker: MapMarker) = findBrowseMapFragment()?.addMapMarker(mapMarker)

    private fun removeAllMapMarkers() = findBrowseMapFragment()?.removeAllMapMarkers()

    private fun setCameraPosition(position: GeoCoordinates) {
        findBrowseMapFragment()?.cameraDataModel?.position = position
    }

    private fun setCameraRectangle(mapRectangle: MapRectangle) {
        findBrowseMapFragment()?.cameraDataModel?.mapRectangle = mapRectangle
    }

    private fun setCameraZoomLevel(zoomLevel: Float) {
        findBrowseMapFragment()?.cameraDataModel?.zoomLevel = zoomLevel
    }

    private fun findBrowseMapFragment(): BrowseMapFragment? =
        supportFragmentManager.findFragmentByTag(BROWSE_MAP_FRAGMENT_TAG)?.let { it as BrowseMapFragment }
}
```

ViewModel
```kotlin
private const val MARGIN = 80

class SearchFromBrowseMapWitchPinsActivityViewModel : ViewModel(), ModuleConnectionProvider {

    val addMapMarkerObservable: LiveData<MapMarker> = SingleLiveEvent()
    val removeAllMapMarkersObservable: LiveData<Any> = SingleLiveEvent()
    val setCameraPositionObservable: LiveData<GeoCoordinates> = SingleLiveEvent()
    val setCameraRectangleObservable: LiveData<MapRectangle> = SingleLiveEvent()
    val setCameraZoomLevelObservable: LiveData<Float> = SingleLiveEvent()

    private val callback: ((searchResultList: List<SearchResult>) -> Unit) = { searchResultList ->
        removeAllMapMarkersObservable.asSingleEvent().call()

        if (searchResultList.isNotEmpty()) {
            if (searchResultList.isOnlyCategory()) {
                (searchResultList.first() as MapSearchResult).loadDetails(Search.SearchDetailListener { mapSearchDetail, state ->
                    if (state == SearchResult.ResultState.Success) {
                        when (mapSearchDetail) {
                            is DetailPoiCategory -> mapSearchDetail.poiList.forEach { addMapMarker(it.position) }
                            is DetailPoiCategoryGroup -> mapSearchDetail.poiList.forEach { addMapMarker(it.position) }
                        }

                        setCameraRectangle(mapSearchDetail.boundingBox)
                    }
                })
            } else {
                searchResultList.toGeoCoordinatesList().let { geoCoordinatesList ->
                    if (geoCoordinatesList.isNotEmpty()) {

                        if (geoCoordinatesList.size == 1) {
                            addMapMarker(geoCoordinatesList.first())
                            setCameraPositionObservable.asSingleEvent().value = geoCoordinatesList.first()
                            setCameraZoomLevelObservable.asSingleEvent().value = 10F
                        } else {
                            val geoBoundingBox = GeoBoundingBox(geoCoordinatesList.first(), geoCoordinatesList.first())
                            geoCoordinatesList.forEach { geoCoordinates ->
                                addMapMarker(geoCoordinates)
                                geoBoundingBox.union(geoCoordinates)
                            }
                            setCameraRectangle(geoBoundingBox)
                        }
                    }
                }
            }
        }
    }

    override val fragment: Fragment
        get() {
            val searchFragment = SearchFragment()
            searchFragment.setResultCallback(callback)
            return searchFragment
        }

    private fun addMapMarker(position: GeoCoordinates) {
        addMapMarkerObservable.asSingleEvent().value = MapMarker.at(position).build()
    }

    private fun setCameraRectangle(geoBoundingBox: GeoBoundingBox) {
        setCameraRectangleObservable.asSingleEvent().value =
            MapRectangle(geoBoundingBox, MARGIN, MARGIN, MARGIN, MARGIN)
    }
}

private fun List<SearchResult>.toGeoCoordinatesList(): List<GeoCoordinates> {
    val geoCoordinatesList = mutableListOf<GeoCoordinates>()
    forEach { searchResult ->
        when (searchResult) {
            is CoordinateSearchResult -> geoCoordinatesList.add(searchResult.position)
            is MapSearchResult -> geoCoordinatesList.add(searchResult.position)
            else -> logInfo("${searchResult.javaClass.simpleName} class conversion is not implemented yet.")
        }
    }
    return geoCoordinatesList
}

private fun List<SearchResult>.isOnlyCategory(): Boolean {
    val firstSearchResult = first()
    return size == 1 && firstSearchResult is MapSearchResult
            && (firstSearchResult.dataType == MapSearchResult.DataType.PoiCategoryGroup
            || firstSearchResult.dataType == MapSearchResult.DataType.PoiCategory)
}
```

### Sample
* [SOURCE CODE][6]

***

## Search - Pre-filled input

The same as the default example, but with a **pre-filled** search input field.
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