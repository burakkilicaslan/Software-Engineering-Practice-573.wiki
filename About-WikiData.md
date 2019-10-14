# What is WikiData? 

```
SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q146.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |



***


Below python code enables query and get data from wikidata using wikidata api endpoint. 

```
API_ENDPOINT = "https://www.wikidata.org/w/api.php"
query = "birds"
params = {
      'action': 'wbsearchentitites',
      'format': 'json',
      'language': 'en',
      'search': query
}
import requests
r = requests.get(API_ENDPOINT, params = params)
r.json()
```


***

Besides There is a python package which provides easy APIs to use wikidata for python. 

`pip install Wikidata`

```
>>> from wikidata.client import Client
>>> client = Client()  # doctest: +SKIP
>>> entity = client.get('Q20145', load=True)
>>> entity
<wikidata.entity.Entity Q20145 'IU'>
>>> entity.description
m'South Korean singer and actress'
>>> image_prop = client.get('P18')
>>> image = entity[image_prop]
>>> image
<wikidata.commonsmedia.File 'File:KBS "The Producers" press conference, 11 May 2015 10.jpg'>
>>> image.image_resolution
(820, 1122)
>>> image.image_url
'https://upload.wikimedia.org/wikipedia/commons/6/60/KBS_%22The_Producers%22_press_conference%2C_11_May_2015_10.jpg'

```