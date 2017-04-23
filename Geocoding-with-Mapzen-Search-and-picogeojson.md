# Geocoding with Mapzen Search and picogeojson

The [Mapzen search
API](https://mapzen.com/documentation/overview/#mapzen-search) performs forward
geocoding and return results as GeoJSON. Using
[picogeojson](https://www.github.com/firtyninemaps/picogeojson) we can quickly
map and visualize data from a list of addresses.

I'm starting with a list of addresses, which I've loaded as a pandas.DataFrame:

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Name</th>
      <th>Address</th>
      <th>City</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Coal Habour Brewing Company</td>
      <td>1967 Triumph St</td>
      <td>Vancouver</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Bomber Brewing</td>
      <td>1488 Adanac St</td>
      <td>Vancouver</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Andina Brewing Company</td>
      <td>1507 Powell St</td>
      <td>Vancouver</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Strange Fellows Brewing Company</td>
      <td>1345 Clark Dr</td>
      <td>Vancouver</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Postmark Brewing</td>
      <td>55 Dunlevy Ave</td>
      <td>Vancouver</td>
    </tr>
  </tbody>
</table>

Each address is forward geocoded

```python
import picogeojson
import requests

breweries = dict()

for _, rec in breweries.iterrows():

    r = requests.get("https://search.mapzen.com/v1/search?text={}, {}?"
                         "size=1?api_key=API_KEY".format(rec.Address, rec.City))

    if r.status_code == 200:
        geo = picogeojson.loads(r.content.decode("utf-8"))
        brewery_results[rec.Name] = geo
```

When picogeojson loads each JSON string, it constructs an object modelled after
a GeoJSON type. The responses from the Mapzen API are GeoJSON
FeatureCollections, so the picogeojson object will be
```
FeatureCollection(
    features : [Feature...],
    [...]
)
```
Each Feature contains a Point geometry member:
```
Feature(
    geometry : Point,
    properties : dict
    [...]
)
```
and each Point has a coordinates member:
```
Point(
    coordinates: [longitude, latitude],
    [...]
)
```
So the longitude and latitude can be accessed from the picogeojson-wrapped
response as
```python
    (longitude, latitude) = geo.features[0].geometry.coordinates[:2]
```

Putting this together, updating our original list of addresses looks like:
```python
names, lons, lats = [], [], []

for name in breweries.Name:
    try:
        longitude = brewery_results[name].features[0].geometry.coordinates[1]
        latitude = brewery_results[name].features[0].geometry.coordinates[0]
    except KeyError:
        longitude = math.nan
        latitude = math.nan
    names.append(name)
    lons.append(longitude)
    lats.append(latitude)

locations = pandas.DataFrame({"Name": names, "Longitude": lons, "Latitudes": lats})
breweries_with_location = pandas.merge(breweries, locations, how="left", on="Name")
```

Now we have:

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Name</th>
      <th>Address</th>
      <th>City</th>
      <th>Latitude</th>
      <th>Longitude</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Coal Habour Brewing Company</td>
      <td>1967 Triumph St</td>
      <td>Vancouver</td>
      <td>-123.064046</td>
      <td>49.284168</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Bomber Brewing</td>
      <td>1488 Adanac St</td>
      <td>Vancouver</td>
      <td>-123.074610</td>
      <td>49.277358</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Andina Brewing Company</td>
      <td>1507 Powell St</td>
      <td>Vancouver</td>
      <td>-123.073795</td>
      <td>49.283278</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Strange Fellows Brewing Company</td>
      <td>1345 Clark Dr</td>
      <td>Vancouver</td>
      <td>-123.077947</td>
      <td>49.272511</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Postmark Brewing</td>
      <td>55 Dunlevy Ave</td>
      <td>Vancouver</td>
      <td>-123.095437</td>
      <td>49.284374</td>
    </tr>
  </tbody>
</table>
