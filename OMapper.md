## Let you choose eager or contextualized instances that talk directly with database as a ORM between Dapper and Entity Framework.

Of course I am not competing with Entity Framework features, since they work are much more enhanced than in OMapper. I also need to be pragmatic enough and assume that they have a whole team concentrated in their Entity Framework code.
The whole point here was to learn how guys out there make an ORM and mainly the reason was to create something better/richer than Dapper following the same idea of Contextualized Instances as DbContext or ObjectContext.

It is thread-safe, you can choose eager or context instances to execute ORM work, you can select multiple ResultSets in the same Select transaction, you can also call stored procedures and map results into CLR objects if columns from SQL use the same convention names or binds in C# POCO classes code through custom attributes BindFrom and BindTo.

You don't need any metadata model as EDMX for this purpose, everything is handled behind the scenes.
You can also configure the instance through the configuration callback that will be called with a FluentAPI notation to configure which properties are primary keys, identities, etc.

I'll drop here a small example of how you can use OMapper or one of OMapper concrete classes.

Lets imagine we have 2 classes, a Category and a Product.


     `public class Category`
    `{`
        `//[Identity]`
        `//[PrimaryKey] --> this is removed, now we use OMapper.Configure() method to configure instead of use custom attributes.`
        `public virtual int id { get; set; }`
        `public virtual string name { get; set; }`
        `public virtual DateTime creationDate { get; set; }`
        `public virtual DateTime lastModifiedDate { get; set; }`
        `public virtual String extraInfo { get; set; }`
    `}`



    `public class Product`
    `{`
        `[Identity]`
        `[PrimaryKey]`
        `public int id { get; set; }`
        `public int categoryId { get; set; }`
        `public string name { get; set; }`
        `public DateTime creationDate { get; set; }`
        `public DateTime lastModifiedDate { get; set; }`
        `public String extraInfo { get; set; }`
    `}`
