# Where does NcSOS get its Metadata?


# Needed Info For Mapping

* definition terms for each of the attributes of a station/sensor.
example from NOAA <br />
`<sml:identifier name="Short Name">` <br />
&nbsp;&nbsp;`<sml:Term definition="urn:ogc:def:identifier:OGC:shortName">` <br />
&nbsp;&nbsp;&nbsp;&nbsp;`<sml:value>adcp0</sml:value>` <br />
&nbsp;&nbsp;`</sml:Term>` <br/>
`</sml:identifier>`

* URN (procedure) for Grid data. Right now it reads: 'urn:tds:station.sos:SST_Global_2x2deg_20120626_0000'. Where that last bit is the file name of the netcdf dataset.

* Vector definitions for station location
example from NOAA <br />
`<swe:Position>` <br />
&nbsp;&nbsp;`<swe:location>` <br />
&nbsp;&nbsp;&nbsp;&nbsp;`<swe:Vector gml:id="STATION_LOCATION" definition="urn:ogc:def:property:OGC:location">` <br />
&nbsp;&nbsp;&nbsp;&nbsp;`</swe:Vector>` <br />
&nbsp;&nbsp;`</swe:location>` <br />
`</swe:Position>`

* Definitions for Time and Quantity fields (used in trajectories)
example from NOAA <br />
`<swe:field name="time">` <br />
&nbsp;&nbsp;`<swe:Time definition="urn:ogc:def:phenomenon:OGC:time">` <br />
&nbsp;&nbsp;&nbsp;&nbsp;`<swe:uom xlink:href="urn:ogc:def:unit:OGC:ISO8601:date"/>` <br />
&nbsp;&nbsp;`</swe:Time>` <br />
`</swe:field>` <br />
`<swe:field name="lat">` <br />
&nbsp;&nbsp;`<swe:Quantity definition="urn:ogc:def:phenomenon:OGC:latitude:wgs84">` <br />
&nbsp;&nbsp;&nbsp;&nbsp;`<swe:uom code="deg"/>` <br />
&nbsp;&nbsp;`</swe:Quantity>` <br />
`</swe:field>`