**Welcome to the MVCMovie wiki!**

1: What method in what class gets called when you run your application and it displays its first page?

When we run the application and it displays its first page it call the class index in home controller.

2: What port is your application running on?

Port # 50303

3: What methods get called when you click on the "About" and "Contact" menu items?

Function about and function contact been called when we click on About or Contact hyperlink.

**PART TWO: ADDING A CONTROLLER**

1: Explain the default route in an MVC application (controller, action, id). Give an example controller name, action name and a parameter.

The default URL routing logic used by ASP.NET MVC uses a format like this to determine what code to invoke: url: "{controller}/{actionname}/{parameters}, defaults: new { controller = "Home", action = "Index", id = "UrlParameter.Optional"}

2: What are the default Controller and Action?

In MVC application default Controller is "Home" and default Action is "Index".

3: What are two different ways to reach action methods with two or more parameters? Describe how you would use each.

We can pass some parameter information from the URL to the controller i.e.: /HelloWorld/Welcome?name=Scott&numtimes=4.  Change Welcome method to include two parameters name & numTimes. The code uses the C# optional-parameter feature to indicate that the numTimes parameter should default to 1 if no value is passed for that parameter.
public string Welcome(string name, int numTimes = 1)
	{
     	    return HttpUtility.HtmlEncode("Hello " + name + ", NumTimes is: " + numTimes);
	}
When we run the application, the ASP.NET MVC model binding system automatically maps the named parameters from  the query string in the address bar to parameters in the method.
This is the one way to reach action method with two or more parameters. 
In second way we could add a route to pass both the name and numtimes in parameters as route data in the URL. For example in the App_Start\RouteConfig.cs file, we will add the "Hello" route:
	routes.MapRoute
	(
           name: "Hello",
           url: "{controller}/{action}/{name}/{id}"
    	);

**PART THREE: ADDING A VIEW**

1: In shared view the text implemented in only one place in the project, but it appears on every page in the application.

I used a file called layout page which is in the shared folder that all other pages use.

2: The ViewBag property enables you to dynamically share values from the controller to the view. It is a dynamic object which means it has no pre-defined properties. You define the properties you want the ViewBag to have by simply adding them to the property. In the view, you retrieve those values by using same name for the property. In other word you can easily pass other parameters between your view template and your layout file.

3: HTML Helpers are used to modify HTML output. HTML helpers are very lightweight. Unlike Web Form controls in ASP.NET, an HTML helper does not have an event model and a view state. In most cases, an HTML helper is just a method that returns a string. In my page it generate a string.