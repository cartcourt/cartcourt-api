# CartCourt API spec

`openapi.yaml` is the contract for the CartCourt API, the single source of truth for every client and the server.

| Repo | Uses it for |
| --- | --- |
| [seanzxx/cartcourt](https://github.com/seanzxx/cartcourt) | The Go server interface (oapi-codegen) and the Expo app's TypeScript client |
| [cartcourt/cartcourt-web](https://github.com/cartcourt/cartcourt-web) | The TypeScript client in `packages/api-client` |
| [cartcourt/cartcourt-ios](https://github.com/cartcourt/cartcourt-ios) | `Models.swift` |
| [cartcourt/cartcourt-android](https://github.com/cartcourt/cartcourt-android) | The Kotlin models in `core` |

Each of them mounts this repo as a git submodule at `openapi/`, so the spec is at `openapi/openapi.yaml` there, and pins a commit of it.

## Changing the API

1. Change `openapi.yaml` here in a PR and merge it.
2. In seanzxx/cartcourt, move the submodule to the new commit, run `make gen` and implement the change on the server.
3. Dependabot opens a PR in each client repo that moves its submodule; regenerate there and update the app.

Changes that remove or rename fields or operations break clients that haven't moved yet, so add first and remove later.
