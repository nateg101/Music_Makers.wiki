We settled on building a 'stateless' way to save a song, using the URL to store the current configuration of the instruments and sequencers.
The state is saved into 5 URL params in the following order:  
  
- 0= _*Lead sequencer state*_
- 1=_*Drum sequencer state*_
- 2=_*Lead Instrument*_
- 3=_*Lead2 sequencer state*_
- 4=_*Lead2 Instrument*_
  
## Saving
When the save button is clicked, the sequencers are read and converted into a string representing their matrices  - e.g. 1 is an active beat, 0 is an inactive beat.
This string is then compressed into base64 and interpolated into the URL presented to the user
  
## Loading
On page load the App looks at the URL and (if params are present) decodes the base64 string back into a binary string representing the various sequencer states. These states are stored in objects used to hold sequencer state when the sequencers are re-rendered (i.e. when the page is resized or the number of octaves is changed). When rendered, the sequencers check this storage for any stored state and apply it to themselves if present.