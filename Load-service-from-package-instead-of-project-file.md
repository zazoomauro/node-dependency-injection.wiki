You should also be able to load a service from an external package (such yarn, npm, etc..)

```yaml
services:
  foo_emitter:
    class: events
    main: EventEmitter
```