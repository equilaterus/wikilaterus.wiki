# General guidelines

* Use PascalCase for class names.
* Use PascalCase for public members.
* Use _camelCase for private or internal members.
* Use camelCase for params.
* Write your code and comments in english.

# Example

```csharp
public class Foo 
{    
    public string Name { get; set; }

    private int _counter;

    public bool SomeMethod(string name)
    {
        if (name == Name)
            return true;
        
        // Do some advanced stuff with a meaningful comment
        // Note that code is separated by an extra line from upper condition.
        foreach (var character in name)
        {
            if (character == 'X')
                continue;

            // Do more stuff
            ...
            ...
            ...
        }
        return ...;
    }
}
```

# Tips

* Use representative names for variables.
* Use comments only when necessary, try to write readable code.
* Separate logic blocks of code by adding extra newlines (like paragraphs).
* Return as fast as you can.
* Use continue to avoid unnecesary nesting ([Linus Torvalds trick](https://www.mono-project.com/community/contributing/coding-guidelines/#indentation)).

# ASP Core Web API Example

```csharp
[Route("api/[controller]")]
[ApiController]
public class UsersController : ControllerBase
{
    protected readonly IUsersRepository _repository;

    public UsersController(IUsersRepository repository)
    {
        _repository = repository;
    }

    [HttpGet]
    [ProducesResponseType(200)]
    public async Task<ActionResult<IEnumerable<User>>> GetAll()
    {
        return await _repository.GetAll();
    }        

    [HttpGet("{username}")]
    [ProducesResponseType(200)]
    [ProducesResponseType(404)]
    public async Task<ActionResult<User>> GetById(string username)
    {
        var item = await _repository.GetByUsername(username);
        if (item == null)
        {
            return NotFound();
        }
        return item;
    }

    [HttpPost]
    [ProducesResponseType(201)]
    [ProducesResponseType(400)]
    public async Task<ActionResult<User>> AddUser(User user)
    {
        await _repository.AddUser(user);
        return CreatedAtAction(nameof(GetById), new { id = user.Username }, user);
    }
}
```

# More information
For more information [see official C# coding conventions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)