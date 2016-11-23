### What is ASP.NET Core
* complete rewrite
* cross platform and open source
* MVC and WebAPI are combined, WebForms is gone
* Everything is a dependency which means low memory footprint
* multi deployment support - cloud, iis, self hosting
* Windows > .NET 4.6 (.NET CLR) > ASP.NET Core (MVC6, EF Core, etc)
* Unix/Windows > .NET Core (CoreCLR) > ASP.NET Core (MVC6, EF Core, etc)
* Unix > Mono
* So .NET Core is for cross platform
* Mono is existing open source cross platform .NET Framework
* CoreCLR is subset of .NET CLR.
* Everything above the .NET layer is a NuGet package like MVC, Logging, Identity etc
* Everything is optional
* Uses existing tooling - like npm, bower, grunt, gulp etc- 

### dotnet commands
* dotnet --help
* dotnet new - creates new project.json and Program.cs
* dotnet restore - looks at project.json and restores dependencies from nuget
* dotnet build - builds the project
* dotnet run - builds and runs
* Entity Framework
    * dotnet ef migrations add <migrationname>
    * dotnet ef database update

### Node commands
* check node version: node -v 
* check npm version: npm -v
* install npm packages: npm i

### Git commands
* clone repo: git clone <repo url> <foldername>

### Bootstrap
* Open source framework for building web apps
* modular and skinnable
* support for 80% of common design metaphors
* Grid system
    * 12 columns
    * cover 9 columns - .col-xx-9
    * skip first 2 and use 8 columns - .col-xx-8 .col-xx-offset-2
    * use first 6, skip 2 and use 3 - .col-xx-6 .col-xx-offset-2 .col-xx-3
    * xx = lg for large 1200px
    * xx = md for medium 992 px
    * xx = sm for small 768 px
    * xx = xs for x-small anything <768px

### Angular
* One way binding from Code to DOM {{}}
* Event binding from DOM to Code ()
* Two way binding (banana in a box), for ex, [(ngModel)]="name"
* Angular follow this pattern for most of the items (component, services, pipes etc) 
    * Create the class with export
    * Define the metadata with a decorator
    * Import what is required
* Component = Template (views) + Class (Properties, Methods, typescript, code supporting view) + Metadata ( Decorator - extra data for angular)
* Data Binding
    * Interpolation
        * From component to DOM
        * ex: {{pageTitle}}
    * Property Binding
        * From component to DOM
        * ex: <img [src]='products.imageUrl'>
    * Event Binding
        * From DOM to component
        * ex: <button (click)='toggleImage()'>
    * Two Way Binding
        * Two way
        * ex: <input [(ngModel)]='listFilter'/>
* Strong Typing
    * Every property has a type
    * Every method has a return type
    * Every method argument has a type
* Style and Template URLs are relative to index.html file.
* Component Lifecycle
    * Managed by Angular
    * stages: Create, Render, Create and Render Children, Process changes (data bind etc), Destroy
    * events: 
        * OnInit - component initialization, retrieve data
        * OnChanges - perform action after change to input properties
        * OnDestory - perform cleanup
        * each of them implement an interface that component can implement.
* Observables
    * Is an array whose items arrive asynchronously over time
    * It is a proposed feature for ES 2016.
    * To use now, angular uses 3rd party reactive extensions (RxJS) library. Angular uses it internally for eventing also.
* HTTP
    * Difference between Promises and Observables
        * Promise returns a single value, Observables work with multiple values over time.
        * Promise is not cancellable, observable is.
        * Observables suport map, filter, reduce and similar operators. Promise doesnt.
* Routing
    * Router Guards - to call some code before navigating to that route
* Modules
    * Help organize functionality
    * Types - Domain: like ngModule, Routed: modules we would route to like ToDo, Service: message service, logger service etc (singletons via providers), Widget: calendar control, modal dialog (Shared but everyone gets their own instance)
    * 
    
    