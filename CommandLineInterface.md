# Console Commands

The _Node Dependency Injection_ provides lots of commands through the `node_modules/.bin/ndi` script.

## Commands

### `config:create`
Helps you to create a default configuration file in the path provided. By default **name** is `service` and **format** is `yaml`. **path** argument **must** be provided

#### Usage
```cli
ndi config:create [options] <path>
```
#### Options
```cli
-n, --name             [services] File name
-f, --format           [yaml]     Configuration file format [yaml|js|json]
-h, --help                        output usage information
```

#### Examples
```cli
# default
node_modules/.bin/ndi config:create /some/path

# with different name
node_modules/.bin/ndi config:create /some/path -n foo_service
node_modules/.bin/ndi config:create /some/path --name=foo_service

# with different format file
node_modules/.bin/ndi config:create /some/path -f json
node_modules/.bin/ndi config:create /some/path --format=json

# with different name and format file
node_modules/.bin/ndi config:create /some/path -n foo_service -f js
node_modules/.bin/ndi config:create /some/path --name=foo_service --format=js
```

### `config:check`
Helps you to check if your configuration file is valid.

#### Usage

```cli
ndi config:check <path>
```
#### Options

```cli
-h, --help                        output usage information
```

#### Examples

```cli
node_modules/.bin/ndi config:check /some/path/file.yaml
```

### `container:service`
Helps you to figure out all the sensible information about a service coming from a container.

#### Usage

```cli
ndi container:service <path> <service>
```
#### Options

```cli
-h, --help                        output usage information
```

#### Examples

```cli
node_modules/.bin/ndi container:service /some/path/file.yaml service.name
```