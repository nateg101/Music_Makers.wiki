Octaves are stored in the root state of the application to allow access from the Octave selector (in the navbar) and all instrument components.
## Lead Components
The Lead components use the `octaves` prop to determine the number of sequencers to render and which octaves those sequencers play. They use this number as an index on the list of octave sets hard coded into their properties:  
``` javascript
// octave sets for a given number of octaves is definited in the Lead.octaveArray
    this.octaveArray = {
      1: [4],
      3: [5,4,3],
      5: [6,5,4,3,2],
      7: [7,6,5,4,3,2,1]
    }

// Referenced and iterated over when rendering the sequencers
 renderLeadSequencers = () => {
    let sequencers = []
    this.octaveArray[this.props.octaves].forEach((octave, i) => {
      sequencers.push(
        <SequencerComponent
          onReady={this.appendToSequencers}
          playNote={this.playNote}
          key={i * this.props.keySeed + 100 * octave}
          midiStorage={this.props.midiStorage}
          octave={octave}
          scale={this.props.scale}
          noteNameClass={'lead'}
          tempStorage={this.props.tempStorage}/>
        )
      })
    return sequencers
  }
```
## Octave Selector
As the `octaves` is stored as a state of the root app, this component simply runs a `this.props.setOctaves` function stored in the root App. This causes the sequencers to rerender with the newly selected number of octaves.