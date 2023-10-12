# RFC 0001 - User Model

```ts
interface User {
  steamid: string
  tracking: TrackedSkin[]
}
```

## Example Interactions

```
GET /user/:id
POST /user/:id
```