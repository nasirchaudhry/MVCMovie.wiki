**PART EIGHT: ADDING SEARCH**

1: Does the Search function use a Get or a Post? Why?

Search function uses a Get because it just have to get the data from the user but doesn’t modifying anything.

2: How does the controller filter the movie results?

The controller use an overload of BeginForm that specifies that the POST request should add the search information to the URL and that it should be routed to the HttpGet version of the Index method.

3: How does the controller know if the user just pressed search (or looking at all the movies)?

If the search field is NULL the controller returns the default result which is all movies but if the search field is not empty, the code further constrains the movies query to limit the selected movies to the specified search.
