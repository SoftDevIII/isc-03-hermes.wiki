When it comes to handling large amounts of geographical data with a focus on scalability and performance, several databases are well-suited for the task. Here are some popular options that we investigated:

* PostgreSQL with PostGIS: PostgreSQL is a powerful open-source relational database management system (DBMS), and PostGIS is an extension that adds support for geographic objects and spatial indexing. PostgreSQL with PostGIS provides robust spatial functionality and excellent scalability. It supports complex queries, and spatial indexes, and can handle large datasets effectively.

* MongoDB: MongoDB is a NoSQL document-oriented database that offers geospatial capabilities through its GeoJSON format. It provides high scalability and performance by distributing data across multiple servers. MongoDB's flexible schema and horizontal scaling make it suitable for handling large amounts of geographical data.

* Apache Cassandra: Cassandra is a highly scalable and distributed NoSQL database. It is designed for handling large-scale data across multiple commodity servers, providing high availability and fault tolerance. Cassandra's decentralized architecture allows it to take massive write and read loads, making it suitable for storing and querying geographical data.

* Apache HBase: HBase is a distributed, scalable, and consistent NoSQL database built on top of Apache Hadoop. It provides high-performance read and writes operations for large-scale data sets. HBase is suitable for handling massive amounts of geographical data, and its integration with Hadoop ecosystem tools enables the processing and analysis of spatial data.

* Elasticsearch: While primarily known as a search engine, Elasticsearch also offers powerful geospatial capabilities. It can store and index geographic data, perform spatial queries, and handle large-scale datasets efficiently. Elasticsearch's distributed architecture and ability to scale horizontally make it a good choice for handling geographical data with high performance.

Choosing the best DBMS for handling large amounts of geographical data depends on your specific requirements, data modeling needs, and existing infrastructure. Consider factors such as the complexity of spatial queries, scalability requirements, data consistency, and the level of support for spatial indexing and analysis when evaluating these options.

We choose at the end of the research  PostgreSQL with PostGIS, because:

PostGIS extends the capabilities of the [PostgreSQL](https://postgresql.org/) relational database by adding support for storing, indexing, and querying geographic data.

PostGIS features include:

* Spatial Data Storage: Store different types of spatial data such as points, lines, polygons, and multi-geometries, in both 2D and [3D](http://postgis.net/docs/PostGIS_Special_Functions_Index.html#PostGIS_3D_Functions) data.

* Spatial Indexing: Quickly [search](http://postgis.net/docs/using_postgis_dbmanagement.html#build-indexes) and retrieve spatial data based on its location.

* Spatial Functions: A wide range of spatial functions that allow you to filter and analyze spatial data, measuring [distances](http://postgis.net/docs/ST_Distance.html) and [areas](http://postgis.net/docs/ST_Area.html), [intersecting](http://postgis.net/docs/ST_Intersection.html) geometries, [buffering](http://postgis.net/postgis.net/docs/ST_Buffer.html), and more.

* Geometry Processing: Tools for [processing](https://postgis.net/docs/ST_Union.html) and [manipulating](https://postgis.net/docs/ST_Translate.html) geometry data, such as [simplification](http://postgis.net/docs/ST_Simplify.html), [conversion](http://postgis.net/docs/ST_AsMVT.html), and generalization.

* Raster Data Support: Storage and processing of [raster data](http://postgis.net/docs/RT_reference.html), such as elevation data and weather data.

* Geocoding and Reverse Geocoding: Functions for [geocoding](http://postgis.net/docs/postgis_installation.html#loading_extras_tiger_geocoder) and reverse geocoding.

* Integration: Access and work with PostGIS using third-party tools such as QGIS, GeoServer, ArcGIS, Tableau, and MapServer.