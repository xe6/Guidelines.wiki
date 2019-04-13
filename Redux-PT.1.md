# Redux

#### Why use Redux?
- Good for managing large state
- Useful for sharing data between containers
- Predictable state management using the 3 principles
- Teaches good practice & architecture solutions

###### The 3 rinciples of Redux
1. Single source of truth (only one state object which describes the actual state of the whole application).
2. State is read only (immutable). It can only be re-created.
3. Changes are made only using pure functions (*reducers*)

###### Terms (described in the order of the data flow)
1. Action (user clicks button, etc.)
2. Reducer (action goes through reducer) - Reducer is a pure function which recieves a plain action and act accordingly influencing the state (re-creating it) based on the action object
3. Store
4. Make Changes

###### Redux is using Flux Pattern

*FLUX*
_Action ---> Dispatcher ---> Store ---> View_
- One-way data flow (only in direction of the arrows above)

