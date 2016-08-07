    using Fluent.Infrastructure.FluentAttribute;
    using Fluent.Infrastructure.FluentRepository;
    using Fluent.Infrastructure.FluentDBContext;
    using [your project].Models;
    
    [FluentRepositoryOf(typeof(Forum))]
    public class ForumRepository : RepositoryBase<Forum>
    {
        public ForumRepository(DBContext Contexto) : base(Contexto) { }
    }
If the model in use contains composition, the repository must inform the items to the framework entity make inclusion '*Context.User.Include(nameForInclusion)*'. To do this, override the Get Inclusions method passing the names to be included as the code below

    [FluentRepositoryOf(typeof(User))]
    public class UserRepository : RepositoryBase<User>
    {
        public ForumRepository(DBContext Contexto) : base(Contexto) { }
        
        protected override string[] GetInclusions()
        {
            return new string[]
            {
                nameof(User.Profile),
                nameof(User.Address)
            };
        }
    }