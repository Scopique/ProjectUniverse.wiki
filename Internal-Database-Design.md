#Why an internal database?
As an application developer by trade, I'm familiar with relational databases and so I had wanted to use that methodology for storing the data in the game. However, it turned out to be really top-heavy, difficult to maintain, and slow to use. My second thought was to use JSON in flat files, but that generated a lot of overhead when having to load and save both static and dynamic data. 

Having static data set internally doesn't seem to trade-off any benefits or detriments to any other methods. It's quick, and the design is such that I can see the database values and modify them easily. 

#MasterDatabase.cs
The master database is a class which contains temporary List\<T\> objects that contain various data objects representing the static data for the game. 

These temporary lists are defined as local properties and are instantiated in the script's Start\(\) method. Then, each temporary list is populated in individual methods. 

Each population method creates an instance of a data object representing an item, a station or jumpgate, a crew member, or a sector (just some examples). These instances are added to the temp list, and at the end of the population method, the temp list is assigned to the proper Master list in DataController. 

##Creating data
Because the creation of data objects can get mind-numbing after a time, I've created an Excel spreadsheet that allows me to enter values and have the correct data object definition created in a final cell. When I am ready to define the temporary list, I copy those final cells and just paste it into the proper population method. This allows me to get a better visual representation of the data I'm working with, and ensures that all properties are accounted for. It also gives me a backup of the data, should I need to update the MasterDatabase due to a crash and corruption scenario.

#Accessing data - DataController.cs
The core of the game is the DataController. This is a singleton object that is the sole accessor of MasterDatabase. As a singleton, it's available to call from anywhere in the game at any time. 

DataController holds all of the Master List\<T\> properties that are populated from MasterDatabase's definitions. If an object needs information from the MasterDatabase, it can access that data through the appropriate _DataController.dataController.List\<T\>_.

DataController also has a few LINQ queries for custom data access, such as GetRandomStation and GetRandomJumpgate. It also contains a centralized random number generator that can be used from anywhere in the game. 

Finally, DataController contains a few global properties such as currentStationID and currentSectorID which can only have one value at a time, but might need to be referenced from many locations.

###Singletons are bad!
Yes, I have heard that singletons are bad because their catch-all nature tends to invite throwing everything into the stew, which leads to difficult to trace issues and other programming bugaboos that developers like to rail against. 

The thing is that instantiating a data access object every time I need to get even the most minute bit of data seems like a terrible waste of time and resources to me. I don't really know if there's any _technical_ overhead to instantiating as needed, but it's a lot easier for me to simply use a singleton pattern where I know all my data resides. 