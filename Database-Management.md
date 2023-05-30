A page for documenting how to manage the database, things like initialisation, new migrations, deploying to Azure.

## Quick Start
Once the repo has been cloned you need to set up the database. 

First install the dotnet-ef cli tool:

`dotnet tool install --global dotnet-ef`

Then, ensuring you're in the API project directory, update the database with each context's migrations:

`dotnet-ef database update --context WeightliftingContext`

`dotnet-ef database update --context UserContext`

## Requirements
### Tools
The Package Manager Console is used to create migrations and update the database. 
Also the dotnet ef tool is no longer part of the .NET Core SDK, so this needs to be installed separately via the pmc:

### Libraries
The following libraries are required:
* EntityFrameWorkCore
* EntityFrameWorkCore.SqlServer
* EntityFrameWorkCore.Tools

## Models and Context
A model is required to create the database, a model of the record we want to store. For example an Athlete is a model. A model just needs to be a class with properties, “supported primitive type or a valid entity type”s. The model also needs to have a primary key.

The context is a separate class (in the Data folder), which extends DbContext from the EntityFrameworkCore namespace. At a minimum it needs a public constructor: 

`public LiftContext(DbContextOptions<LiftContext> options)`
            `: base(options)`
        `{`
        `}`

And a DbSet property for each model requiring mapping to the db. 

Additionally here you can specify the relationships between models. 

I think by default, any model with a <ModelName><Id> property, that property is created as a foreign key.
But in `protected override void OnModelCreating(ModelBuilder modelBuilder)` you can specify one to many/many to many etc relationships, thus:

`modelBuilder.Entity<Set>()`
                `.HasOne(s => s.Exercise)`
                `.WithMany(e => e.Sets);`

Here a Set has one Exercise, which can have many Sets. 

Once we’ve let the Context know about all the Models we want to DB, and their relationships, we let the Startup class know about the Context.

## Database
Before we can migrate stuff, we need to create the database. This is just done manually via the SQL Server Object Explorer. We’ll need this to exist so we can grab the connection string to give to Startup.

## Startup
The Startup class needs to be told about the db, in the ConfigureServices function:

`services.AddDbContext<LiftContext>(options =>`
                    `options.UseSqlServer(Configuration.GetConnectionString("liftContext")));`

Where liftContext is specified in appsettings.json:

`"AllowedHosts": "*",`
  `"ConnectionStrings": {`
    `"liftContext": "Server=(localdb)\\MSSQLLocalDB;Initial Catalog=liftContext;Integrated Security=True;Connect Timeout=30;Encrypt=False;TrustServerCertificate=False;ApplicationIntent=ReadWrite;MultiSubnetFailover=False"`
  `}`

Once this is setup, we can create a migration.

## Migrations
A new migration is created any time we want to make a change to the database, including initially creating tables based on the models we've created.

In the Package Manager Console: 

`dotnet ef migrations add <MigrationName>`

Then to update the database with this migration:

`dotnet ef database update`

This should create all the tables for the Models we specified in the Context.

In this application we have two Contexts, so we need to specify which Context we want to create a migration for, and we can also specify an output directory for the migration to be saved in:

`dotnet ef migrations add AddSessions --context WeightliftingContext --output-dir Data/Migrations/Weightlifting/`

Then we need to specify which Context we're updating the db after creating the migration:

`dotnet ef database update --context WeightliftingContext`
