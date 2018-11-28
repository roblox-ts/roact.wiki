These are the parts of JSX that arent supported by `roblox-ts/rbx-roact` right now, either due to limitations of Roact or due to not yet being implemented.

## Text between elements (⚠️ Roact Limitation)
`roblox-ts` will explicitly show an error message about this during compilation.
```jsx
<frame>Text here is not supported</frame>
```

## Spread attributes
`roblox-ts` will silently fail on this.
```jsx
<frame {...props}/>
```

## Boolean attribute defaulting to "true"
`roblox-ts` will silently fail on this.
```jsx
<frame Active/>
```

## Expressions (Most, ⚠️ Roact Limitation)
### Disallowed
`roblox-ts` will explicitly error if you try and use literal expressions

String
```jsx
<frame>{"Hello, World!"}</frame>
```
Number, or any sort of numeric expression
```jsx
<frame>{10}</frame>
```
Variable
```jsx
<frame>{variable}</frame>
```
Arrow Function
```jsx
<frame>{() => ...}</frame>
```
### Allowed
Function Call (Roact.Element return type only)
```jsx
function test(): Roact.Element {
    return <frame/>;
}

<screengui>{test()}</screengui>
```