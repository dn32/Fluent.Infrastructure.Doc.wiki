<h4>Using AutoMapper on models</h4>
Use the attribute **FluentMapTo** on with the main model specifying the type mapping for Automatic links AutoMapper

```C#
using Fluent.Infrastructure.FluentAttribute;
using Fluent.Infrastructure.FluentModel;
using System;

namespace YourNamespace.Models
{
    [FluentMapTo(typeof(ForumForm))]
    public class Forum : BaseEntityClass
    {
        [Required]
        public string Description { get; set; }
        [Required]
        public DateTime UpdateDate { get; set; }
    }

    public class ForumForm : BaseEntityClass
    {
        [Required]
        public string Name { get; set; }
    }
}
```

FluentMapTo can receive many types. Thus informed all types are mapped to the primary type and for each main types.


If you need to map entities in a customized manner, implement the IFluentMap interface and perform the mapping using [AutoMapper](https://github.com/AutoMapper/AutoMapper/wiki/) settings.
```C#
using YourNamespace.Models;
using AutoMapper;
using Fluent.Infrastructure;
using System;

namespace YourNamespace.Mapper
{
    public class ForumMap : IFluentMap
    {
        public void Setup(IMapperConfiguration configure)
        {
            configure.CreateMap<ForumForm, Forum>()
                 .ForMember(x => x.Description, opt => opt.MapFrom(src => src.Name))
                 .ForMember(x => x.UpdateDate, opt => opt.MapFrom(src => DateTime.Now));

            configure.CreateMap<Forum, ForumForm>()
                 .ForMember(x => x.Name, opt => opt.MapFrom(src => src.Description));
        }
    }
}
```
When you map a type as exemplified above, it is possible to use this type in forms to save the entity, edit, or even to list. To this must be defined in the secondary controller type in the second type parameter.

```C#
using Fluent.Infrastructure.FluentController;
using [your project].Models;

public class ForumController : ControllerBase<Forum, ForumForm>
{
}
```