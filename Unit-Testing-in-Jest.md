# Unit Testing in Jest
The issue with running tests in Jest was the lack of a window.AudioContext for Nexus to hook into, so this had to be mocked.  
Enzyme is used to allow us to shallow mount (i.e. without child components) React components for unit testing
## Mock File
In `src/__mocks__/AudioContext.js` a fake audiocontext is added to the window when imported
  
## Test Setup
in `src/setupTests.js` we configure the Enzyme adapter and import the AudioContext mock:  
``` Javascript
import './__mocks__/AudioContext'
import { configure } from "enzyme";
import Adapter from "enzyme-adapter-react-16";

configure({ adapter: new Adapter() });
```

## Run tests
Now we can mount a component with Enzyme and check that it works correctly:
``` Javascript
// navbar.test.js
import React from "react";
import NavbarMain from './navbar'
import { shallow } from 'enzyme'

describe('app component testing', function() {
  it('renders successfully', function() {
    const wrapper = shallow(<NavbarMain />);

    expect(wrapper.find('.Nav-title').text()).toEqual('Synesthesia')
  });
});
```
