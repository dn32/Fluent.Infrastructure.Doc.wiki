All entities that are to be persisted should be informed in DbContext.
Your DbContext must inherit from DbContext

```C#
using System.Data.Entity;
using Fluent.Infrastructure.FluentDBContext;
using YourNamespace.Models;

public class DbContextLocal : DBContext
{
    public DbContextLocal() : base(@"Data Source=.\SQLEXPRESS;Initial Catalog=Fluent_Infrastructure_Example; Integrated Security = true;") { }

    public DbSet<Forum> Forum { get; set; }
}
```