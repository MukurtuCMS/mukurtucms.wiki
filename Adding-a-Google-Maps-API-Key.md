# Adding a Google Maps API Key

As of June 22, 2016 Google requires an API key for use of Google Maps for new sites (https://maps-apis.googleblog.com/2016/06/building-for-scale-updates-to-google.html). Without this key, the maps will not display in Mukurtu.

* Register for an API key here: https://developers.google.com/maps/documentation/javascript/get-api-key
* On your Mukurtu site, copy your new API key to these two fields:
   * /admin/config/content/geofield_gmap
   * /admin/config/content/geofield_map
* You may need to clear the Drupal cache before maps will work