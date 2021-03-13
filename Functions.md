## NOTE: Every documentations were written in TypeScript, based of '***.d.ts'
## THEY ARE SYSTEM API. It isn't helpful and useful for clients.

# SILSupport Function
```
Check whether the client supports SIL.JS.
```
```typescript
function SILSupport(): boolean
```

# ThreadWorker Function
```
Working method on the new Thread. It'll be to String when the Thread will be runned.
```
```typescript
function ThreadWorker(func: VoidFunction, params: Array<any>, tNumber: number): never
```

# Encrypt Function
```
Encrypt SIL System Datas.
```
```typescript
function encrypt(string: string): Array<number>
```

# Decrypt Function
```
Decrypt SIL System Datas.
```
```typescript
function decrypt(array: Array<number>): string
```