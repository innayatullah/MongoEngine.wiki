Welcome to the MongoEngine wiki!

Perform following steps to use MongoEngine.

1. Add reference to MongoEngine.dll or install package from nuget using `Install-Package MongoEngine` command.
2. Create Models by inheriting BaseDbModel class.
3. Create repository object like 

        var repo = new GenericMongoRepository<Department>();

4. Call CRUD methods like 

        repo.Add(new Department
            {
                Name = "Admin",
                Description = "Administration Department"
            });

5. Following are the CRUD methods available and their description.

**GetAll()**   Gets all the records present in the collection.

**Get(string id)**    Gets the record with *id* if present in the collection.

**Add(T item)**    Adds a new item to the collection.

**Remove(string id)**    Removes the item from collection with *id*.

**Update(T item)**    Updates the item in the collection if present.

**RemoveAll()**    Removes all the items in the collection.
