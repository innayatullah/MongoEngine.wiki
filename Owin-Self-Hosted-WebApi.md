A self hosted WebApi project is added in this solution. It acts as a sample application to use MongoEngine to perform CRUD operations on MongoDB.

**NOTE:** *Mongo DB should be installed and running*
***
Create a console application in visual studio and name it *WebApi*

**Use Nugget Package Manager to install following Packages to your *WebApi* project**
* Newtonsoft.Json
* Microsoft.AspNet.WebApi.OwinSelfHost
* mongocsharpdriver
* System.Linq.Dynamic

Create following startup class in your solution.

    public class Startup
        {
            // This method is required by Katana:
            public void Configuration(IAppBuilder app)
            {
                var webApiConfiguration = ConfigureWebApi();
                // Use the extension method provided by the WebApi.Owin library:
                app.UseWebApi(webApiConfiguration);
            }
            private HttpConfiguration ConfigureWebApi()
            {
                var config = new HttpConfiguration();
                config.Routes.MapHttpRoute(
                    "DefaultApi",
                    "api/{controller}/{action}/{id}",
                    new { id = RouteParameter.Optional });
                return config;
            }
        }

Open *Program.cs* file in your *WebApi* solution.
In *Main* function add following code

    var baseUri = "http://localhost:8080";
    Console.WriteLine("Starting web Server...");
    WebApp.Start<Startup>(baseUri);
    Console.WriteLine("Server running at {0} - press Enter to quit. ", baseUri);
    Console.ReadLine();

Add a *Controllers* folder in your solution.

Create a class *DepartmentsController* and inherit it from *ApiController*

Add your api methods in the controller.

Save and Run the application.

Use any rest client i.e. Postman for Chrome to access your api.

Use following address to access the API *http://localhost:8080/api/Departments/{your-action}*

***
## Edit 26-02-2016
* User Management Added
* Attribute routing added to controllers
* Used following github project for implementing IdentityUser Management *https://github.com/InspectorIT/MongoDB.AspNet.Identity/tree/v2*