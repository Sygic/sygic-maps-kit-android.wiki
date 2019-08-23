Welcome to the [SygicMapsKit Android][1] wiki!

This project is a powerful open-source library based on [Sygic Maps SDK][2] which can be used to display rich map content and interact with it. Each component is divided into a **independent module** and the basic unit for each module is [UiKit][3] component with can be used independently.

```
             Modules                   UiKit View Models              UiKit Views

+-----+     +-----------------+       +------------------+           +-------------+
| APP +--+->+ BrowseMapModule +---+-->+ CompassViewModel +-------+-->+ CompassView +--+
+-----+  |  +-----------------+   |   +------------------+       |   +-------------+  |
         |                        |                              |                    |
         |  +-----------------+   |   +-------------+            |   +-------------+  |
         +->+      ...        +--->   |     ...     +------------>   |     ...     +-->
         |  +-----------------+   |   +-------------+            |   +-------------+  |
         |                        |                              |                    |
         |  +------------------+  |   +-----------------------+  |   +--------------+ |
         +->+ NavigationModule +-->   | ZoomControlsViewModel +-->   | ZoomControls +->
            +------------------+  |   +-----------------------+  |   +--------------+ |
                                  |                              |                    |
            +--------------+      |   +--------+                 |   +--------+       |
            | CommonModule +<-----+   | Common +<----------------+   | Common +<------+
            +--------------+          +--------+                     +--------+
```

### Modules

- [BrowseMap](https://github.com/Sygic/sygic-maps-kit-android/wiki/Module-Browse-Map)
- [Search](https://github.com/Sygic/sygic-maps-kit-android/wiki/Module-Search)
- [Navigation](https://github.com/Sygic/sygic-maps-kit-android/wiki/Module-Navigation)

### UiKit components

- [Compass](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Compass)
- [Infobar](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Infobar)
- [PoiDetail](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-PoiDetail)
- [PositionLockFab](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-PositionLockFab)
- [RoutePreviewControls](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Route-Preview-Controls)
- [Search Result List](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Search-Result-List)
- [Search Toolbar](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Search-Toolbar)
- [SignpostViewFull](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Signpost-View-Full)
- [SignpostViewSimplified](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Signpost-View-Simplified)
- [ZoomControls](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-ZoomControls)

[1]: https://github.com/Sygic/sygic-maps-kit-android
[2]: https://www.sygic.com/enterprise/maps-navigation-sdk-api-developers
[3]: https://github.com/Sygic/sygic-maps-kit-android/tree/master/uikit