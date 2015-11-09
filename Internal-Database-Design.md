##Why an internal database?
As an application developer by trade, I'm familiar with relational databases and so I had wanted to use that methodology for storing the data in the game. However, it turned out to be really top-heavy, difficult to maintain, and slow to use. My second thought was to use JSON in flat files, but that generated a lot of overhead when having to load and save both static and dynamic data. 

Having static data set internally doesn't seem to trade-off any benefits or detriments to any other methods. It's quick, and the design is such that I can see the database values and modify them easily. 

##MasterDatabase.cs
The master database is a class which contains temporary List<T> objects that contain various data objects representing the static data for the game. 

These temporary lists are defined as local properties and are instantiated in the script's Start() method. Then, each temporary list is populated in individual methods. 

Each population method creates an instance of a data object representing an item, a station or jumpgate, a crew member, or a sector (just some examples). These instances are added to the temp list, and at the end of the population method, the temp list is assigned to the proper Master list in DataController. 

##Creating data
Because the creation of data objects can get mind-numbing after a time, I've created an Excel spreadsheet that allows me to enter values and have the correct data object definition created in a final cell. When I am ready to define the temporary list, I copy those final cells and just paste it into the proper population method. This allows me to get a better visual representation of the data I'm working with, and ensures that all properties are accounted for. It also gives me a backup of the data, should I need to update the MasterDatabase due to a crash and corruption scenario.