Create a cotntroller for each entity, so that the input and output is through him.
Several methods can be overridden in the controller, or can be used directly from the view.

```C#
using Fluent.Infrastructure.FluentController;
using [your project].Models;

public class ForumController : ControllerBase<Forum, ForumForm>
{
}
```

The parameters of ControllerBase are: Entity type and entity type for handling and consultations. The type for manipulation can be a derivative of the parent entity, or own. This may be in [[Using AutoMapper on models|https://github.com/dn32/Fluent.Infrastructure/wiki/Using-AutoMapper-on-models]]

Once this is done, all operations will be available for overwriting in your controller, service, validation and repository.
Just submit a view to **Add(T entity)** that information will be trafficked by the relevant departments and if successfully validated, will be saved in the database.