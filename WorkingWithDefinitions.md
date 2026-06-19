# Working with definitions

Build and customize service definitions programmatically before compilation.

You may sometimes want to use definitions to build your container or to modify the container behaviour, for example in compiler pass process methods.

### Using definition to build your container
```js
import {ContainerBuilder, Definition} from 'node-dependency-injection'

let container = new ContainerBuilder()
let definition = new Definition(SomeClass)
container.setDefinition('some_manager', definition)
```

This is a shortcut of

```js
import {ContainerBuilder, Definition} from 'node-dependency-injection'

let container = new ContainerBuilder()
container.register('some_manager', SomeClass)
```

You can also send arguments in the definition constructor like:

```js
import {ContainerBuilder, Definition, PackageReference} from 'node-dependency-injection'

let container = new ContainerBuilder()
let definition = new Definition(SomeClass, [
	'some_string_dependency', 
	new PackageReference('some-npm-package')
])
container.setDefinition('some_manager', definition)
```

### Method Calls

If the service you are working with uses setter injection then you can manipulate any method calls in the definitions as well:

```js
definition.addMethodCall('setLogger', [new Reference('logger')]);
```

### Service as private

```js
definition.public = false
```

### Get service instance as factory

```js
definition.setFactory(SomeManager, 'getFactory')
```

### Set service as deprecated

```js
definition.deprecated = 'Example of message deprecation'
```

### Set service as lazy

```js
definition.lazy = true
```

### Add tag to service

```js
definition.addTag('tag_name')
```

### Add property to service

```js
definition.addProperty('property_name', new Reference('app.some_manager'))
```

### Container definition methods

* **findTaggedServiceIds**(**string** _tagName_): **Iterable<Definition>** `get a list of tagged services Definitions`
* **hasDefinition**(**string** _serviceName_): **boolean** `find out if there is an serviceName definition`
* **has**(**string** _serviceName_): **boolean** `find out if there is an serviceName definition or alias`
* **getDefinition**(**string** _serviceName_): **Definition** `get the serviceName definition`
* **findDefinition**(**string** _serviceName_): **Promise<Definition>** `get the definition with the serviceName ID or alias`
* **setDefinition**(**Definition** _definition_): **Definition** `sets a definition to register in to the container`
* **removeDefinition**(**string** _serviceName_): **boolean** `removes an already set definition`