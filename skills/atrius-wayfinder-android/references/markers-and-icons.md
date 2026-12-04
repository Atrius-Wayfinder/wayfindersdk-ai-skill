# Map markers and POI icons

Covers adding custom bitmap markers at a position on a floor, handling marker taps, and replacing the map badge (icon) of an existing POI.

Sources:
- https://docs.atrius.com/docs/map-markers-poi-icons-1
- SDK 4.2.10 source: `LLLocusMapsFragment.kt` (`showMarker`, `overrideMapBadge`, `LLOnMarkerClickListener`)

Both APIs need a ready map. Call them on the main thread after `PROGRESS_BAR_FRACTION_FINISH`.

## Add a marker

```kotlin
// fun showMarker(markerID: String, ordinal: Int, position: LLLatLng, bitmap: Bitmap,
//                onMarkerClickCallback: LLOnMarkerClickListener? = null)
private fun onMapReady() {
    LLPOIDatabase().getPOIDetails("lax", "870", object : LLOnGetPOIDetailsCallback {
        override fun successCallback(poi: LLPOI) {
            val bitmap = BitmapFactory.decodeResource(resources, R.drawable.my_marker)
            mapFragment.showMarker(
                "starbucks-marker",          // unique ID; you receive it back on tap
                poi.level.ordinal,           // ORDINAL (Int floor number), not a level ID
                poi.latLng,
                bitmap,
                object : LLOnMarkerClickListener {
                    override fun onMarkerClick(markerID: String) { /* tapped */ }
                }
            )
        }
        override fun failureCallback(throwable: Throwable) { }
    })
}
```

```java
// Java: no @JvmOverloads, so always pass the 5th argument (null if you don't need taps).
mapFragment.showMarker("MarkerID", poi.getLevel().getOrdinal(), poi.getLatLng(), bitmap, null);
```

- The marker shows only while the map is displaying that **ordinal**, meaning that floor level across buildings.
- Markers accumulate. Each call appends to the SDK's marker list. Use unique IDs.
- There is **no API to remove individual markers, by design.** Markers are cleared when the venue is reloaded with `showVenue`. Don't invent `removeMarker`.
- Marker taps take priority over POI taps.
- Use reasonably small bitmaps: each marker image is added to the MapLibre style.
- The deprecated overloads `showMarker(markerID, levelID: String, position, bitmap)` and the bounding-box variant still exist. Use the ordinal form.

## Replace a POI's map icon

```kotlin
// fun overrideMapBadge(poiID: String, bitmap: Bitmap)
mapFragment.overrideMapBadge("869", BitmapFactory.decodeResource(resources, R.drawable.newspaper_icon))
```

- This applies to both the untapped and tapped states. Other behaviour is unchanged, for example the icon still appears only at sufficient zoom.
- To place an image somewhere that isn't a POI, use `showMarker`.

## Replacing SDK UI icons in general

The docs mention supplying your own images that follow the SDK's naming and size specifications, usually with the integration team. Android resource merging lets an app drawable with the same name as an SDK drawable (`ll_*`) override it. That is unofficial unless Atrius gives you the names. Name your own resources without the `ll_` prefix so they don't override SDK resources by accident.

## Pitfalls

- Passing `poi.level.id` (a String) where `ordinal: Int` is expected fails to compile. The String overload is deprecated.
- Calling before the map is ready throws `IllegalStateException`.
- Java callers who omit the listener argument fail to compile.
- There is no remove-marker API (by design).
