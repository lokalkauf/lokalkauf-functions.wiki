OSM Data Import allows importing the data from the OSM data pool via https://lokalwirkt.de interfaces to http://lokalkauf.org .  We want to integrate the Open Data strategy into our platform on the one hand and benefit from it on the other. Above all, this enables lokalkauf.org to simplify the registration process for traders, since a large part of their master data is already contained in the OSM data set. In the best case, they only need to assign a password and the rest is already there.



![](https://raw.githubusercontent.com/lokalkauf/lokalkauf-functions/wiki/Folie1.png)

## Interfaces Import/export

The interfaces provided by lokalwirkt.de will be used for this purpose. Since the basic principle of OpenData is not only taking but also giving, there will also be a data export, which exports the data back to OSM via the lokalwirkt.de interfaces. 



## Data classification (Categories)

The OSM data must be processed and classified before it can be found on the platform. The OSM data contains not only the trader data relevant for lokalkauf.org, but also irrelevant data, such as schools, police stations or even sports fields. Depending on the category, this data must be classified in advance in order to import only the relevant data into the system. 


## Completeness index

A further processing step is the qualification of the data. A kind of completeness index is to be formed, which defines the completeness of a data set. Depending on this completeness index, the visibility of this data in the system can be controlled. For example, the retailer should only be displayed in the system if his data record is at least 85% full. The 100% does not refer to the OSM attributes but to the domain-specific requirements of the lokalkauf.org platform. This needs to be defined even more precisely.

## Normalization (transformation)

The OSM data in [GeoJSON (RFC 7946)](https://tools.ietf.org/html/rfc7946) should be transformed or normalized into the lokalkauf.org format before import. This enables central data storage in the lokalkauf system. The system also still allows direct registration of the dealers. Depending on the dealer's permission, the data should also be exported back into OSM. The essential attributes of the OSM data, such as **osm_id** or **osm_modified**, must be retained to enable a bi-directional synchronization mechanism.


# extended registration and synchronisation process

![](https://github.com/lokalkauf/lokalkauf-functions/blob/wiki/Folie2.png?raw=true)




# registration process

The registration is to be extended, with the aim of simplifying matters for the trader. For this purpose, a job or process is to be implemented that sends the trader an invitation by e-mail. The e-mail contains a personalized link that takes the trader to a simplified registration view. There, the trader can see all his master data that has already been imported into the system using OSM Import. In the best case, the retailer only needs to enter a password and is logged in to the system. 

## OSM export job

The changes to the master data are to be exported back to OSM via lokalwirkt.de interfaces. There will also be a job that does this at regular intervals. The data in the domain-specific data format will be transformed into the OSM( GeoJSON) Format.

## filling in missing data

in a separate job, the missing data can be filled in and imported back into the system. 

## OSM data synchronization 

It is important that the data flow between OSM and lokalkauf.org is bi-directional. This is the only way the Open Data principle works. It means that the data does not simply have to be deleted and new data uploaded, but that intelligent synchronization mechanisms have to be implemented, because the data has to be updated and restored from two different directions. This is a special challenge for which a detailed specification is still to be developed. 

<p>&nbsp;<br/><br/><br/></p>
<img src="https://www.lokalkauf.org/assets/lokalkauf-pin.svg" width="100"/>
<p>&nbsp;<br/><br/><br/></p>