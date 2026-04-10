# Routes

### fastapi

- `GET` `/users` params() ✓
- `POST` `/users` params() ✓

### django

- `ALL` `/api/users/` params()
- `ALL` `/api/users/<int:id>/` params(id)

## GraphQL

### QUERY
- `name`

## WebSocket Events

- `WS` `eventName` — `src/detectors/graphql.ts`
- `WS-ROOM` `room` — `src/detectors/graphql.ts`
- `WS` `room:*` — `src/detectors/graphql.ts`
