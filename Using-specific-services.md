Specific services are useful for dealing with business rules that are intividuais for each concept in various operations.
Inheriting from ServiceBase, you should inform the type for which the service is intended and FluentServiceOf attribute should also contribute to type.
The example below shows how the forum service could add the date to update the register to update the entity.

```C#
using Fluent.Infrastructure.FluentAttribute;
using Fluent.Infrastructure.FluentService;
using Fluent.Infrastructure.FluentDBContext;
using [your project].Models;

[FluentServiceOf(typeof(Forum))]
public class ForumService : ServiceBase<Forum>
{
    public ForumService(DBContext Context) : base(Context) { }

    public override Forum Add(Forum entity)
    {
        entity.UpdateDate = DateTime.Now;
        return base.Add(entity);
    }

    public override int Update(Forum entity)
    {
        entity.UpdateDate = DateTime.Now;
        return base.Update(entity);
    }
}
```