## **STEPS TO CREATE A DONET CORE WEB API**

**dotnet new** -> provides list of .net core templates

**dotnet new webapi -n <project_name>** -> to create web api template

**Adding Dependency injection:**

In StartUp class ConfigureServices method->`services.AddScoped<ICommanderRepo, MockCommanderRepo>();`

In controller inject the interface in controller -> 

`private readonly ICommanderRepo _repository;`

`public CommandsController(ICommanderRepo repository) => _repository = repository;`
  

**Adding Cors**

ConfigureServices method -> `services.AddCors();`

Configure method ->  `app.UseCors(builder => builder`
                         `.AllowAnyOrigin()`
                         `.AllowAnyMethod()`
                         `.AllowAnyHeader());`

**Configuring sql server using entity framework:**

`dotnet add package Microsoft.EntityFrameworkCore`

`dotnet add package Microsoft.EntityFrameworkCore.Design`

`dotnet add package Microsoft.EntityFrameworkCore.SqlServer`

Install ef tool:

`dotnet tool install --global dotnet-ef`

Add configuration in appsettings.json

To use db first approach

`dotnet ef dbcontext scaffold "Server=SHASTRY;Database=harshaDB;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -o Models --force`

To store connection string

`dotnet user-secrets init`

`dotnet user-secrets set ConnectionStrings.HarshaDbConnection "Server=SHASTRY;Database=harshaDB;Trusted_Connection=True;"`

`dotnet ef dbcontext scaffold Name=ConnectionStrings.HarshaDbConnection  Microsoft.EntityFrameworkCore.SqlServer -o Models --force`

 startup class ConfigureServices method -> `services.AddDbContext<harshaDBContext>(opt => opt.UseSqlServer      (Configuration.GetConnectionString("HarshaDbConnection")));`

**Creating Dto's and map Dto to model**

`dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection`

 startup class ConfigureServices method -> `services.AddAutoMapper(AppDomain.CurrentDomain.GetAssemblies());`

Create a profile and mapper -> Profiles/CommandsProfile


