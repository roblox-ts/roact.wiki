# Component Classes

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
> ⚠️ This class cannot be inherited

# Component API
## defaultProps
```ts
class ... extends Roact.Component<S, P> {
    static defaultProps: P = {
        // ...
    };
}
```
If `defaultProps` is defined on a stateful component, any props that aren't specified when a component is created will be taken from there.

## constructor
```ts
class ... extends Roact.Component<S, P> {
    constructor(props: P) {
        super(props);
        // ...
    }
}
```
The constructor is called exactly once when a new instance of a component is created. It can be used to set up the initial `state` as well as any non-`render` related values directly on the component.

## render
```ts
class ... extends Roact.Component<S, P>{
    public render(): Roact.Element;
}
```
`render` describes what a component should display at the current instant in time.

> ℹ️ Roact assumes that `render` act likes a pure function: the result of `render` must depend only on `props` and `state`, and it must not have side-effects.

> ⚠️ rbx-roact will not compile without `render` being defined.