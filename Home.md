Welcome to the MongoEngine wiki!

Perform following steps to use MongoEngine.

1. Add reference to MongoEngine.dll or install package from nuget using "Install-Package MongoEngine" command.
2. Create Models by inheriting BaseDbModel class.
3. Create repository object like `var repo = new GenericMongoRepository<Department>();`
4. Call CRUD methods like `repo.Add(new Department
            {
                Name = "Admin",
                Description = "Administration Department"
            });`
