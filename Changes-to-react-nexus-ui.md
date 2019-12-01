# React NexusUI
We made some customisations to this library to get it working the way we wanted to. You can find the new version at [this forked repo](https://github.com/kevindhanna/react-nexusui)
  
## Changes
### Add props
``` Typescript
// in Sequencer.tsx
export const Sequencer = React.memo(function Sequencer(
  {
    size = [400, 200],
    mode = "toggle",
    rows = 5,
    columns = 10,
// add color prop
    color = '#000',
// add a midi note to return
    note = 60,
    onChange = () => {},
    onStep = () => {},
    onReady = () => {}
  }: SequencerProps,

// in types.ts
export type SequencerProps = {
  size?: Size;
  mode?: ButtonProps["mode"];
  rows?: number;
  columns?: number;
// add color prop type check
  color?: string;
// add note type heck
  note?: number;
  onChange?: (change: SequencerChange, note: number) => any;
  onStep?: (change: boolean[], note: number) => any;
  onReady?: (select: Nexus.Sequencer) => any;
};
```
### Alter listener callbacks
``` Typescript
// in Sequencer.tsx
// make callbacks execute with state and note
    sequencer.current.on("change", (newState: SequencerChange) => {
      onChange(newState, note);
    });
    sequencer.current.on("step", (newState: boolean[]) => {
      onStep(newState, note);
    });
```