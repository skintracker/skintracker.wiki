# User Model RFC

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