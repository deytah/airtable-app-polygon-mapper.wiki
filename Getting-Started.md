## Configure App Settings

Once the app is installed, you will be prompted to configure its settings.

If you do not have a Mapbox account yet, you can sign up at [https://account.mapbox.com/auth/signup/](https://account.mapbox.com/auth/signup/). You will need a Public Access Token. You can learn more about Access Tokens at [https://docs.mapbox.com/help/how-mapbox-works/access-tokens/](https://docs.mapbox.com/help/how-mapbox-works/access-tokens/)

Settings:
- **Mapbox Public Access Token**: The app cannot render a map canvas until your token is saved.
- **Geometry field**: This is a shared named field across all tables. It should contain the "geometry" part of a GeoJSON feature.
  - Currently supports Polygon and MultiPolygon geometry types.
  - We recommend using the "Long Text" field type, which supports up to 100,000 characters.
- **Label field (optional)**: This is a shared field across all tables. Defaults to your table's primary field, if empty.
- **Use background images (optional)**: Toggle the setting to configure raster sources for your map composed of images. Each image is paired with GeoJSON geometry to place it on the map. You can use background images as references when drawing new features.
  - **Table**: The table containing your collection of images.
  - **Image Field**: The field in your selected table containing the background images.
  - **Geometry Field**: The field in your selected table containing the background images' geometry. The image will be contained inside the coordinates provided.

## Format your Geometry

The app uses the user's Active View to build a `FeatureCollection`, complete with properties (parsed from the record ID and primary field). For it to join your data together properly, **your geometry needs to only include geometry**.

Here is an example of valid geometry for a Polygon:
```
{
  "type": "Polygon",
  "coordinates": [
    [
      [-138, 60],
      [-110, 60],
      [-110, 40],
      [-138, 40],
      [-138, 60]
    ]
  ]
}
```

If your polygon is showing up on a wrong part of the map, double check that your geometry coordinates are in the correct order: `[longitude, latitude]`.

If you are exporting GeoJSON from Thanados:
- You can use [Thanados GeoJSON to CSV Converter](https://thanados-geojson-to-csv.netlify.app/) to download a CSV and use with the "CSV importer" Airtable app.
- The Converter will extract the required geometry in the format needed for this app.