
    using Fluent.Infrastructure.FluentAttribute;
    using Fluent.Infrastructure.FluentService;
    using Fluent.Infrastructure.FluentValidation;
    using Fluent.Infrastructure.FluentDBContext;
    using Fluent.Infrastructure.FluentContract;
    using [your project].Models;
    
    [FluentValidationOf(typeof(Forum))]
    public class ForumValidation : ValidationBase<Forum>
    {
        public ForumValidation(IServiceBase<Forum> service) : base(service) { }
    }