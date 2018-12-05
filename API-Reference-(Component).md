## class Roact.Component
The base component instance that can be extended to make stateful components.

```ts
class ... extends Roact.Component<S, P>
```
- `S` is the type of the `state`.
- `P` is the type of the `props`.
Both can be omitted if not required. If you want to use `props` but not `state`, simply put `{}` as your state. If you want to use `state` but not `props`, omit `P`. 


## class Roact.PureComponent
Exactly like `Roact.Component` except `shouldUpdate` is handled differently.
```ts
class ... extends Roact.PureComponent<S, P>
```


## class Roact.Portal
```ts
interface PortalProps { instance: Instance; }
class Roact.Portal extends Roact.Component<{}, PortalProps>
```
> _⚠️ This class cannot be inherited ⚠️_