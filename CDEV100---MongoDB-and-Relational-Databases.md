### The features typically found relational database management systems that MongoDB does not include for scalability reasons
- MongoDB does not support JOINS.
- MongoDB does not support Transactions. Since MongoDB updates a single document atomically, it does not need to support transactions for multiple table updates, as required by RDBMS. It does not need to support transactions across multiple collections.


### How relational data models typically differ from data models in MongoDB

***MySQL <==>MongoDB**

Table <==>Collection

Row<==>Document

Column<==>Field

Joins<==>Embedded documents, linking

- Development is simplified as MongoDB documents map naturally to modern, object-oriented programming languages. Using MongoDB removes the complex object-relational mapping (ORM) layer that translates objects in code to relational tables. MongoDB’s flexible data model also means that your database schema can evolve with business requirements. 
- MongoDB can also be scaled within and across multiple distributed data centers, providing new levels of availability and scalability previously unachievable with relational databases like MySQL. As your deployments grow in terms of data volume and throughput, MongoDB scales easily with no downtime, and without changing your application. In contrast, to achieve scale with MySQL often requires significant, custom engineering work.
- A concrete example would be the booking engine behind a travel reservation system, which also typically involves complex transactions. While the core booking engine might run on MySQL, those parts of the app that engage with users – serving up content, integrating with social networks, managing sessions – would be better placed in MongoDB

