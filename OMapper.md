Choose an eager ORM or contextualized ORM that talk directly with database with features/potential between Dapper and Entity Framework.

Of course I am not competing with Entity Framework features, since they work are much more enhanced than in OMapper. I also need to be pragmatic enough and assume that they have a whole team concentrated in their Entity Framework code.
The whole point here was to learn how guys out there make an ORM and mainly the reason was to create something better/richer than Dapper following the same idea of Contextualized Instances as DbContext or ObjectContext.

It is thread-safe, you can choose eager or context instances to execute ORM work, you can select multiple ResultSets in the same Select transaction, you can also call stored procedures and map results into CLR objects if columns from SQL use the same convention names or binds in C# POCO classes code through custom attributes BindFrom and BindTo.

You don't need any metadata model as EDMX for this purpose, everything is handled behind the scenes.
You can also configure the instance through the configuration callback that will be called with a FluentAPI notation to configure which properties are primary keys, identities, etc.

I'll drop here a small example of how you can use OMapper or one of OMapper concrete classes.

Lets imagine we have 2 classes, a Category and a Product.

    public class Category
    {
        //[Identity]
        //[PrimaryKey] --> this is removed, now we use OMapper.Configure() method to configure instead of use custom attributes.
        public virtual int id { get; set; }
        public virtual string name { get; set; }
        public virtual DateTime creationDate { get; set; }
        public virtual DateTime lastModifiedDate { get; set; }
        public virtual String extraInfo { get; set; }
    }



    public class Product
    {
        [Identity]
        [PrimaryKey]
        public virtual int id { get; set; }
        public virtual int categoryId { get; set; }
        public virtual string name { get; set; }
        public virtual DateTime creationDate { get; set; }
        public virtual DateTime lastModifiedDate { get; set; }
        public virtual String extraInfo { get; set; }
    }


Now lets imagine that we have our database that matches the same model as this:

    CREATE TABLE [dbo].[Category](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[name] [nvarchar](max) NOT NULL,
	[creationDate] [date] NOT NULL DEFAULT (getdate()),
	[lastModifiedDate] [date] NOT NULL,
	[extraInfo] [nvarchar](max) NULL
);

    CREATE TABLE [dbo].[Product](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[categoryId] [int] NOT NULL,
	[name] [nvarchar](max) NOT NULL,
	[creationDate] [date] NOT NULL,
	[lastModifiedDate] [date] NOT NULL,
	[extraInfo] [nvarchar](max) NULL,
	
	foreign key([categoryId]) references Category([id])
);


Now we need to create an ORM instance that receives a connection string and will be talking with that storage all the time.

    OMapperContextExecuter oMapperInstance = new OMapperContextExecuter(CONNECTION_STRING);

we can configure our primary keys and Identities through FluentAPI as the next example:

    oMapperInstance.Configuration(i =>
            {
                i.For<Category>().PrimaryKey(x => x.id)
                                 .Identity(x => x.id)                           
                                ;

                //i.For<Product>().PrimaryKey(x => x.name)
                //                .Identity(x => x.id);
            });


And finally you can start to use the ORM instance like this:


    Category c1 = new Category
            {
                name = "Kitchen",
                creationDate = DateTime.Now,
                lastModifiedDate = DateTime.Now
            };

            Category c2 = new Category
            {
                name = "Sports",
                creationDate = DateTime.Now,
                lastModifiedDate = DateTime.Now
            };

            Category c3 = new Category
            {
                name = "Eletronics",
                creationDate = DateTime.Now,
                lastModifiedDate = DateTime.Now
            };

            mapper.InsertMany(c1, c2, c3);
            //mapper.Insert(c2);
            //mapper.Insert(c3);

            c1.name = "kitchen_updated";
            c2.name = "Sports_updated";
            c3.name = "Eletronics_updated";

            mapper.Submit();

            IList<Category> categories = mapper.Select<Category>();

            if (categories.Count > 0)
            {
                categories[0].lastModifiedDate = DateTime.Now;
                categories[0].name += "updated";
            }

            if (categories.Count > 1)
            {
                categories[1].lastModifiedDate = DateTime.Now;
                categories[1].name += "updated";
                categories[1].extraInfo = "ExtraINFO here";
            }

            mapper.Delete(c1);
            mapper.Submit();


You will see that identity properties will receive their identity automatically and also, only updated properties take place in the Update Command created by OMapper at runtime. Deletion is pretty much done with the primary key.


If you want to see the full usage of this framework, please have a look into the ConsoleApplication that makes the benchmarks between Entity Framework vs OMapper [here](https://github.com/goncalod/csharp/blob/master/src/CustomComponentsFramework/CustomComponents.ConsoleApplication/OMapperProgram.cs)



