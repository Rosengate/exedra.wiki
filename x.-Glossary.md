## Glossary
Throughout the codes, and doc, you'll find a lot of terms such as Application, Context, Routing Group, Finding and etc.

### Exedra\Application
The object you'll first be working with. The kernel of your application. It's build as ```Exedra\Container\Container```. Mainly to do a services registry and things. Available across all of your execution runtime.

#### Exedra\Path
The path object, a utility class for an access to numerous paths of your application. The initial ```app->path```, serve as the root path of your project.

#### Exedra\Config
Available on both ```Exedra\Application``` and ```Exedra\Runtime\Context```. Use this to store some configurations.

### Exedra\Runtime\Context
The object which only available on runtime. It's also built as a container. You can also use this to register things and so on.