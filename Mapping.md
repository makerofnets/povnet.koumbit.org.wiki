### Mapping Modules

Geocoder
Geofield Map

Geofield
Geofield is a module for storing geographic data in Drupal 7 & Drupal 8. It supports all geo-types (points, lines, polygons, multitypes etc.)
https://www.drupal.org/project/geofield


GeoPHP

OpenLayers
Displays content with geo data as layers on top of base maps
https://www.drupal.org/node/1481374

Address field

Povnet Content Types
Povnet Views

* [Addressfield](https://www.drupal.org/project/addressfield) to store location information for advocates,
* Geocoder to convert that to latitude & longitude, 
* Geofield to store the latitude & longitude, 
* [OpenLayers](https://www.drupal.org/project/openlayers) to display this information on a map using Google Maps, Open street map, or another supported mapping
provider as a backend.

Koumbit
Gmap & Location were the most common choices in D6 and they are
available in D7 but in my opinion these modules aren't as well designed
or flexible as a new set of alternative modules which appeared in D7. I
suggest using Addressfield to store location information for advocates,
Geocoder to convert that to latitude & longitude, Geofield to store the
latitude & longitude, and Openlayers to display this information on a
map using Google Maps, Open street map, or another supported mapping
provider as a backend. In addition to showing a map on the page of each
advocate, that would allow us to present all the advocates together on
a map of Canada -- users could zoom in to see the region of interest to
them. We could also provide proximity searching & filtering based on
taxonomy terms (eg. type of service provided) using Views, as outlined
in this tutorial: https://www.drupal.org/node/1714680. I'm not sure
it's necessary to use the taxonomy system to specify the region of an
advocate once they're all on a map. I can write a script to migrate the
data from D6 Location to D7 Addressfield for you (I've done this
several times before).

Gmap & Location were the most common choices in D6 and they are
available in D7 but in my opinion these modules aren't as well designed
or flexible as a new set of alternative modules which appeared in D7. I
suggest using Addressfield to store location information for advocates,
Geocoder to convert that to latitude & longitude, Geofield to store the
latitude & longitude, and Openlayers to display this information on a
map using Google Maps, Open street map, or another supported mapping
provider as a backend. In addition to showing a map on the page of each
advocate, that would allow us to present all the advocates together on
a map of Canada -- users could zoom in to see the region of interest to
them. We could also provide proximity searching & filtering based on
taxonomy terms (eg. type of service provided) using Views, as outlined
in this tutorial: https://www.drupal.org/node/1714680. I'm not sure
it's necessary to use the taxonomy system to specify the region of an
advocate once they're all on a map. I can write a script to migrate the
data from D6 Location to D7 Addressfield for you (I've done this
several times before).
Gmap & Location were the most common choices in D6 and they are
available in D7 but in my opinion these modules aren't as well designed
or flexible as a new set of alternative modules which appeared in D7. I
suggest using Addressfield to store location information for advocates,
Geocoder to convert that to latitude & longitude, Geofield to store the
latitude & longitude, and Openlayers to display this information on a
map using Google Maps, Open street map, or another supported mapping
provider as a backend. In addition to showing a map on the page of each
advocate, that would allow us to present all the advocates together on
a map of Canada -- users could zoom in to see the region of interest to
them. We could also provide proximity searching & filtering based on
taxonomy terms (eg. type of service provided) using Views, as outlined
in this tutorial: https://www.drupal.org/node/1714680. I'm not sure
it's necessary to use the taxonomy system to specify the region of an
advocate once they're all on a map. I can write a script to migrate the
data from D6 Location to D7 Addressfield for you (I've done this
several times before).

hi, kara.

thanks for splitting up the advocate pages. thanks to that, i've now succeeded in migrating the applications and advocates with addresses and assigning a latitude/longitude, plus showing the advocates on a map: http://povnet.koumbit.org/advocates

there are lots of display options for the map, but this shows you in general what's possible. i made that by following the tutorial which i'd mentioned earlier: https://www.drupal.org/node/1714680. i hope you like it!

i also took a few minutes to remove a lot of invalid fields and filters from imported views. the views will require manual cleanup; in particular to correct references to taxonomy terms and node teasers, since both of those are stored differently in drupal 7.

so, it's now over to you to work on the drupal 7 theme, views, and presentation of the site! i can do another migration of your content right before you launch the final site, which will include all the pages that have been changed or added after today. if you edit pages on the current dev site, that work will be lost when i do the final migration. or if you find any bugs in the migration, let me know.

good luck with the rest of the site upgrade! if you'd like more help from us, that can be arranged (we'd have to figure out a new bank of hours for that additional work, though).

cheers,
matt