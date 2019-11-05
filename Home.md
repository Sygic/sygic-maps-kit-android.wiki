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

- [Browse Map](https://github.com/Sygic/sygic-maps-kit-android/wiki/Module-Browse-Map)
- [Search](https://github.com/Sygic/sygic-maps-kit-android/wiki/Module-Search)
- [Navigation](https://github.com/Sygic/sygic-maps-kit-android/wiki/Module-Navigation)

### UiKit components

- [Action Menu](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Action-Menu)
- [Compass](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Compass)
- [Current Speed View](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Current-Speed-View)
- [Infobar](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Infobar)
- [Place Detail](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Place-Detail)
- [Position Lock Fab](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Position-Lock-Fab)
- [Route Preview Controls](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Route-Preview-Controls)
- [Search Result List](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Search-Result-List)
- [Search Toolbar](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Search-Toolbar)
- [Signpost View Full](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Signpost-View-Full)
- [Signpost View Simplified](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Signpost-View-Simplified)
- [Simple Lanes View](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Simple-Lanes-View)
- [Speed Limit View](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Speed-Limit-View)
- [Zoom Controls](https://github.com/Sygic/sygic-maps-kit-android/wiki/UiKit-Zoom-Controls)

[1]: https://github.com/Sygic/sygic-maps-kit-android
[2]: https://www.sygic.com/enterprise/maps-navigation-sdk-api-developers
[3]: https://github.com/Sygic/sygic-maps-kit-android/tree/master/uikit