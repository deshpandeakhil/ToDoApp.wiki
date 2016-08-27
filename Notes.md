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