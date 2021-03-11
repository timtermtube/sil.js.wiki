## NOTE: Every documentations were written in TypeScript, based of '***.d.ts'

# Wrapper
```
It's real thing to use SIL.JS! If function SILSupport() doesn't return true, It's not constructed to that. and It's also exported as default.
```

``` typescript
interface Wrapper {
    THREADS: Array<SIL>;
    newThread: VoidFunction
}

/* newThread(func: VoidFunction, name="WorkingAnt", params=Array<any>) */
/* It creates new thread and It also returns Thread is constructed as SIL. */

# __SIL Interface
```
Construct the core for running the new thread. It is used on a class, SIL.
```

```typescript
interface __SIL {
        __TEMPURL: string;
        __WORKER: Worker;
        name: string,
        number: number,
        sendAndBack: null,
    }
```

# SIL Class
```
Construct the core for running the new thread. It uses interface, __SIL.
```

```typescript
class SIL implements __SIL {
    public __WORKER: Worker;
    public name: string;
    public number: number;
    public __TEMPURL: string;
    public sendAndBack: null;

    constructor(func: VoidFunction, name: string, params: Array<any>, number: number);
    /* constructor(): Construct new core */

    killThis(): never
    /* killThis(): Kill specified Thread that includes on this class */
}
```