**PART SIX: SCAFFOLDING CONTROLLERS**
1: What file handles validation for numbers in this application?

jquery.validate.js

2: What is the razor directive to repeat each movie?

When we created the movie controller, Visual Studio automatically included the following @model statement at the top of the Details.cshtml file: @model MvcMovie.Models.Movie.  This @model directive is the razor directive to repeat each movie.

3: In what folder is your database stored?

App_Data folder.

**PART SEVEN: UNDERSTANDING SCAFFOLDING CONTROLLERS**

1: Which HTTP verb is used to load the Edit form?

Get is used to load the edit form.

2: Which HTTP verb is used to store updates?

Post is used to store updates.

3: Name 4 Razor directives that can help build a form to edit an item in your model. Describe what each of them do.

1)	@Html.DisplayNameFor(model => model.Title): this Razor directive gets the display name for the model.

2)	@Html.AntiForgeryToken(): Generates a hidden form field (anti-forgery token) that is validated when the form is submitted.

3)	@Html.DisplayFor(modelItem => item.Title): Returns HTML markup for each property in the object that is represented by the Systme.Linq.Expressions.Expression expression.

4)	@Html.DropDownList("movieGenre", "All"): Returns a single selection select element using the specified HTML helper, the name of the form field, and an option label.

