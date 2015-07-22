**PART EIGHT: ADDING SEARCH**

1: Does the Search function use a Get or a Post? Why?

Search function uses a Get because it just have to get the data from the user but doesn’t modifying anything.

2: How does the controller filter the movie results?

The controller use an overload of BeginForm that specifies that the POST request should add the search information to the URL and that it should be routed to the HttpGet version of the Index method.

3: How does the controller know if the user just pressed search (or looking at all the movies)?

If the search field is NULL the controller returns the default result which is all movies but if the search field is not empty, the code further constrains the movies query to limit the selected movies to the specified search.

**PART NINE: MIGRATION AND SEEDING**

1: What is the method that creates the initial values in the database?

Add or Update / Upsert method creates the initial values in the database.

2: Why is it important to ensure that records are added only when they do not already exist? Under what conditions would records already exist?

The Seed method runs with every migration, we can't just insert data, because the rows we are trying to add will already be there after the first migration that creates the database. The "upsert" operation prevents errors that would happen if we try to insert a row that already exists, but it overrides any changes to data that we may have made while testing the application. With test data in some tables we might not want that to happen. In some cases when we change data while testing we want our changes to remain after database updates. That’s why it is important to ensure that records are added only when they do not already exist. It is because we ran the application after we deleted the database and before we executed update-database.

3: What two methods must you run to migrate your database both forward and backward?

Up Method and Down Method.
