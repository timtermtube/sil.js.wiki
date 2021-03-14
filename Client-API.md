## There is Client API documentation. It's super useful and helpful for clients.
## These documentations was written with only methods.

# Wrapper
```
It exports as default. It'll be written as the form like... (SILJS.{each methods}).
```

``` typescript
interface Wrapper {
    THREADS: Array<SIL>;
    newThread(func: Function, name: string, params: Array<any>, return_callback: Function): SIL
}
```

# newThread
```
Create a thread. It returns SIL (It means new Thread) (a count of thread in SIL.JS.).
```

``` Typescript
SILJS.newThread = function (func: Function, name: string, params: Array<any>, return_callback: Function)): SIL
```