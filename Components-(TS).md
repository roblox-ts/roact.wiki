Component Classes in Roact with regular TypeScript work differently due to the differences between Lua and TypeScript.
If you want a more "native" support, TSX support for Roact is in the works and will be available in the future.

Following the guide [Incrementing Counter, Part Three](https://roblox.github.io/roact/guide/state-and-lifecycle/#incrementing-counter-part-three):

```ts
import * as Roact from 'rbx-roact';
const Players = game.GetService("Players");
const LocalPlayer = Players.LocalPlayer!;

const Clock = Roact.Component.extend("Clock");
let clockRunning: boolean = false;

function init(self: Roact.self.init) {
    self.state = {
        currentTime: 0
    }
}

function render(self: Roact.self.render) {
    let currentTime = self.state.currentTime;

    return Roact.createElement("ScreenGui", {}, {
        TimeLabel: Roact.createElement("TextLabel", {
            Size: new UDim2(1, 0, 1, 0),
            Text: `Time Elapsed: ${currentTime}`
        });
    });
}

function didMount(self: Roact.self.didMount) {
    clockRunning = true;
    
    spawn(() => {
        while (self.running)
        {
            self:setState(state => {
                return { currentTime: state.currentTime + 1 }
            });
        }

        wait(1);
    });
}

function willUnmount(self: Roact.self.willUnmount) {
    clockRunning = false;
}

Clock.init = init;
Clock.render = render;
Clock.didMount = didMount;
Clock.willUnmount = willUnmount;

const handle = Roact.mount(Roact.createElement(Clock), PlayerGui, "Clock UI");
wait(10);
Roact.unmount(handle);
```

Type-Safing
=============
The above example unfortunately has the side-effect of using `any` for `props` and `state`. This might be unwanted. It also means we can't assign or retrieve values inside the component itself, e.g. we used `clockRunning` rather than  `self.running`

The fix
------------

Roact.Component.extend has three optional generic arguments, `state`, `props` and `fields`.

`state` is the state table.
`props` is the props table.
`fields` are the values accessible by self.


Now this is the updated example using type safety.

```ts
import * as Roact from 'rbx-roact';
const Players = game.GetService("Players");
const LocalPlayer = Players.LocalPlayer!;

interface IClock {
    running: boolean;
}
interface IClockState { 
    currentTime: number;
}
interface IClockProps { }

const Clock = Roact.Component.extend<IClockState, IClockProps, IClock>("Clock");

function init(self: Roact.self.init) {
    self.state = {
        currentTime: 0
    }
}

function render(self: Roact.self.render) {
    let currentTime = self.state.currentTime;

    return Roact.createElement("ScreenGui", {}, {
        TimeLabel: Roact.createElement("TextLabel", {
            Size: new UDim2(1, 0, 1, 0),
            Text: `Time Elapsed: ${currentTime}`
        });
    });
}

function didMount(self: Roact.self.didMount) {
    self.running = true;
    
    spawn(() => {
        while (self.running)
        {
            self:setState(state => {
                return { currentTime: state.currentTime + 1 }
            });
        }

        wait(1);
    });
}

function willUnmount(self: Roact.self.willUnmount) {
    self.running = false;
}

Clock.init = init;
Clock.render = render;
Clock.didMount = didMount;
Clock.willUnmount = willUnmount;

const handle = Roact.mount(Roact.createElement(Clock), PlayerGui, "Clock UI");
wait(10);
Roact.unmount(handle);
```