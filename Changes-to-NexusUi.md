# Nexus UI
We wanted to be able to have a different colour for every note in an octave to make the interface intuitive. Our first solution to this was to have a sequencer for every note, but this performed poorly. You can find the updated module [here](https://github.com/kevindhanna/nexus-ui)
## Display Changes
We were able to alter the NexusUI module to use up to 7 colours for every sequencer by changing the following code:
### Sequencer
``` javascript
// in NexusUI.js, within the definition of the Sequencer constructor
// starting line 4855

function buildInterface() {
// add a list of colours to iterate through, 7 colours for the 7 notes in an octave
  let colors = [
    '#ffff00',
    '#ee82ee',
    '#ffa500',
    '#008000',
    '#0000ff',
    '#4b0082',
    '#ff0000'
  ]
  this.cells = [];
// iterate over the rows of the sequencer
  for(var rowIndex = 0; rowIndex < this.rows; rowIndex++) {
// iterate over the columns for the given row
    for(var j = 0; j < this.columns; j++){
      var i = j + rowIndex * 16
      var _location = this.matrix.locate(i);
      // returns {row,col}

      var container = document.createElement("span");
      container.style.position = "absolute";

      var cell = new MatrixCell(container, {
        component: true,
        index: i,
        row: _location.row,
        column: _location.column,
        mode: this.mode,
        matrix: this
      }, this.keyChange.bind(this, i));

      //  cell.matrix = this;
      if (touch.exists) {
        cell.pad.index = i;
        cell.preClick = cell.preMove = cell.preRelease = function () {};
        cell.click = cell.move = cell.release = function () {};
        cell.preTouch = cell.preTouchMove = cell.preTouchRelease = function () {};
        cell.touch = cell.touchMove = cell.touchRelease = function () {};
      }
// add the colour as a property of the cell
      cell.color = colors[rowIndex % colors.length]
      this.cells.push(cell);
      this.element.appendChild(container);
    }
  }
  this.sizeInterface();
}
```
### MatrixCell
This part uses the above colour definition if present when rendering the button:  

``` javascript
// within the MatrixCell definition in NexusUI.js, starting line 4746
render: {
  value: function render() {
    if (!this.state) {
      this.pad.setAttribute("fill", this.matrix.colors.fill);
    } else {
// defaults to the assigned colour, falls back to the NexusUI defaults
      this.pad.setAttribute("fill", this.color || this.matrix.colors.accent);
    }
  }
}
```
## Timing Changes
We had an issue with synchronising the 7+ sequencers on the page at any time, so came up with a solution by minimally editing the Nexus Sequencer to use a Nexus.Interval that is created as a property of the window:
### Sequencer
``` javascript
// NexusUI.js line 4819
if(!window.NexusInterval) {
  window.NexusInterval = new Nexus.Interval(200, function () {}, false);
} 

this.interval = window.NexusInterval
this.interval.events.push(this.next.bind(this))
```
This stores the 'next' function that advances teh sequencer in an array on teh Interval, which is stored on the window.
### Interval
Then we edited the Interval to use this new advance method on every tick:  
``` javascript
// in NexusUI.js, line 9339
// this _event function is called at every tick
_event: {
  value: function _event(e) {
    this.events.forEach((event)=>{
      event(e)
    })
    this.index++;
  }
},
```