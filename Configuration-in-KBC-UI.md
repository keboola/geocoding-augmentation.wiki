#### 1. Choose Geocoding v2 from list of extractors

[[images/ui1.png]]

#### 2. Create new configuration and give it some name as usual

[[images/ui2.png]]

#### 3. Add extraction configuration

1. Add one or more input tables to input mapping. Please note that the table must have exactly one column with locations (or two columns with latitudes and longitudes in case of reverse geocoding) or you have to map the one (or two) columns in the configuration.
2. Add exactly one table to output mapping which will be filled with result of geocoding.
3. Fill parameters configuration. It is in json format and must contain method of geocoding, data provider and other optional parameters like api key or locale. See https://github.com/keboola/geocoding-augmentation#configuration for more details

[[images/ui3.png]]