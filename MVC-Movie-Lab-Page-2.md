**PART FOUR: ADDING A MODEL**

1: What is a DbSet<Movie>?  (use the C# names "generics" and "collections")

A DbSet represents the collection of all entities in the Context, or that can be queried from the database, of a generics type. DbSet objects are created from a DbContext using the DbContext.Set method.

2: What is the {get; set;} syntax, and what does it do?

{Get; set;} syntax is an "auto property" which is shorthand for writing a property with a "backing field." Get and set are accessors, meaning they're able to access data and info in private fields (usually from a backing field) and usually do so from public properties.
Get and set access information from private fields that we otherwise wouldn't be able to access. Get can only read information from that private field and return it. Set can only write information in that private field. But by having a property with both get and set we're able do both of those functions.
I’d like to explain using an example let's say the code is referring to genres of music. So within the class Genre, we're going to want different genres of music. Let's say we want to have 3 genres: Hip Hop, Rock, and Country. To do this we would use the name of the Class to create new instances of that class.
Genre g1 = new Genre(); 
Genre g2 = new Genre();
Genre g3 = new Genre();

**PART FIVE: CONFIGURING DATABASES**

1: How does your DBContext derived class find the database?

By default, the Entity Framework looks for a connection string named the same as the object context class. We’ll add a connection string that specifies a LocalDB database located in the App_Data  folder.

2: Where are ConnectionStrings stored?

ConnectionStrings are stored in an html file called web.config which is located in the root folder.

3: What is the format for a connection string?

Connection string consists of three parameters: name = “ “, connectionstring = “ “ and providername = “ “.

