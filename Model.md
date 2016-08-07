Whenever you create a template you want to persist in the database, implement **BaseEntityClass** thus the logical exclusion will may be made to that entity.
```C#
using System;
using Fluent.Infrastructure.FluentModel;
using System.ComponentModel.DataAnnotations;

namespace YourNamespace.Models
{
    public class Forum : BaseEntityClass
    {
        [Required]
        public string Description { get; set; }
        [Required]
        public DateTime UpdateDate { get; set; }
    }
}
```