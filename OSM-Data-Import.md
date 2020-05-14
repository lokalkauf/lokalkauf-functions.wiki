OSM Data Import allows importing the data from the OSM data pool via https://lokalwirkt.de interfaces to http://lokalkauf.org .  We want to integrate the Open Data strategy into our platform on the one hand and benefit from it on the other. Above all, this enables lokalkauf.org to simplify the registration process for traders, since a large part of their master data is already contained in the OSM data set. In the best case, they only need to assign a password and the rest is already there.



![](https://raw.githubusercontent.com/lokalkauf/lokalkauf-functions/wiki/Folie1.png)

## Interfaces Import/export

The interfaces provided by lokalwirken.de will be used for this purpose. Since the basic principle of OpenData is not only taking but also giving, there will also be a data export, which exports the data back to OSM via the lokalwirken.de interfaces. 

## Data classification (Categories)

The OSM data must be processed and classified before it can be found on the platform. The OSM data contains not only the trader data relevant for lokalkauf.org, but also irrelevant data, such as schools, police stations or even sports fields. Depending on the category, this data must be classified in advance in order to import only the relevant data into the system. 


## Completeness index

A further processing step is the qualification of the data. A kind of completeness index is to be formed, which defines the completeness of a data set. Depending on this completeness index, the visibility of this data in the system can be controlled. For example, the retailer should only be displayed in the system if his data record is at least 85% full. The 100% does not refer to the OSM attributes but to the domain-specific requirements of the lokalkauf.org platform. This needs to be defined even more precisely.

## Normalization (transformation)

The OSM data in [GeoJSON (RFC 7946)](https://tools.ietf.org/html/rfc7946) should be transformed or normalized into the lokalkauf.org format before import. This enables central data storage in the lokalkauf system. The system also still allows direct registration of the dealers. Depending on the dealer's permission, the data should also be exported back into OSM. The essential attributes of the OSM data, such as **osm_id** or **osm_modified**, must be retained to enable a bi-directional synchronization mechanism.



![](https://github.com/lokalkauf/lokalkauf-functions/blob/wiki/Folie2.png?raw=true)