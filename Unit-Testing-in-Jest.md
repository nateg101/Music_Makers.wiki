# Unit Testing in Jest
The issue with running tests in Jest was the lack of a window.AudioContext for Nexus to hook into, so this had to be mocked.
## Mock File
In src/__mocks__/AudioContext.js a fake audiocontext is added to the window when imported
## Test