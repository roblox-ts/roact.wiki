Following the guide [Incrementing Counter, Part Three](https://roblox.github.io/roact/guide/state-and-lifecycle/#incrementing-counter-part-three):

```jsx
import { Players } from 'rbx-services';
import * as Roact from 'rbx-roact';
const Player = Players.LocalPlayer!;
const PlayerGui = Player.FindFirstChildOfClass("PlayerGui");

interface ClockState {
    currentTime: number;
}

interface ClockProps { }

class Clock extends Roact.Component<ClockState, ClockProps>
{
    private running: boolean = false;

    constructor(props: ClockProps) {
        super(props);

        this.state = {
            currentTime: 0
        }
    }

    willUnmount()
    {
        this.running = false;
    }

    didMount()
    {
        this.running = true;

        coroutine.wrap(() => {
            while (this.running)
            {
                this.setState(state => {
                    return {currentTime: state.currentTime + 1};
                });

                wait(1);
            }
        })();
    }

    public render(): Roact.Element {
        let {currentTime} = this.state;

        return <screengui>
            <textlabel Key="Clock" Size={new UDim2(1, 0, 1, 0)}
                Text={`Time Elapsed: ${currentTime}`}/>
        </screengui>;
    }
}

Roact.mount(<Clock/>, PlayerGui, "Clock");
```