## NOTE: Every documentations were written in TypeScript, based of '***.d.ts'
## THEY ARE SYSTEM API. It isn't helpful and useful for clients.

# __SIL Interface
```
Construct the core for running the new thread. It is used on a class, SIL.
```

``` typescript
interface __SIL {
    __TEMPURL: string;
    __WORKER: Worker;
    name: string,
    number: number,
    sendAndBack: VoidFunction,
    __RETURNCALLBACK: VoidFunction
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
    public __RETURNCALLBACK: VoidFunction;

    constructor(func: VoidFunction, name: string, params: Array<any>, number: number, returnCB: VoidFunction);
    /* constructor(): Construct new core */

    killThis(): never
    /* killThis(): Kill specified Thread that includes on this class */
}
```