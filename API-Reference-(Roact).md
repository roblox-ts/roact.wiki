# Methods
## Roact.createElement
```ts
function createElement(
    component: string | typeof Roact.Component, 
    props?: Dictionary<string, any> | Properties<Roact.Component>,
    children?: Roact.Element[] | Dictionary<string, Roact.Element[]>
): Roact.Element;
```
Creates a new Roact element representing the given `component`. Elements are lightweight descriptions about what a Roblox Instance should look like, like a blueprint!

The children argument should be specified as a dictionary of names to elements.

`component` can be a string, a function, or a component class created by `class MyComponentClass extends Roact.Component`.

> _⚠️ Once props or children are passed into the createElement, make sure not to modify them! ⚠️_

## Roact.mount
```ts
function mount(
    element: Roact.Element,
    parent?: Instance,
    key?: string,
): Roact.ComponentInstanceHandle;
```

Creates a Roblox Instance given a Roact element, and optionally a parent to put it in, and a key to use as the instance's `Name`.

The result is a `ComponentInstanceHandle`, which is an opaque handle that represents this specific instance of the root component. You can pass this to APIs like `Roact.unmount` and the future debug API.

## Roact.reconcile
```ts
function reconcile(
    instanceHandle: ComponentInstanceHandle,
    element: Roact.Element
): ComponentInstanceHandle;
```
Updates an existing instance handle with a new element, returning a new handle. This can be used to update a UI created with `Roact.mount` by passing in a new element with new props.

`reconcile` can be used to change the props of a component instance created with `mount` and is useful for putting Roact content into non-Roact applications.

> _⚠️ `Roact.reconcile` takes ownership of the `instanceHandle` passed into it and may unmount it and mount a new tree!_
> _Make sure to use the handle that `reconcile` returns in any operations after reconcile, including `unmount`. ⚠️_

## Roact.unmount
```ts
function unmount(
    instanceHandle: ComponentInstanceHandle
): void;
```
Destroys the given `ComponentInstanceHandle` and all of its descendents. Does not operate on a Roblox Instance -- this must be given a handle that was returned by `Roact.mount`.

## Roact.oneChild
```ts
function oneChild(
    children?: Roact.Element[]
): Roact.Element | undefined;
```
Given a dictionary of children, returns a single child element.

If `children` contains more than one child, `oneChild` function will throw an error. This is intended to denote an error when using the component using `oneChild`.

If `children` is `undefined` or contains no children, `oneChild` will return undefined.

> _⚠️ You should ensure that the returned result is not `undefined` before returning it via the `render()` method. ⚠️_

## Roact.createRef
```ts
function createRef(): Roact.Ref; // implictly defined as typeof Instance reference
```
```ts
function createRef<T extends Rbx_Instance>: Roact.Ref<T>; // explicit type reference
```