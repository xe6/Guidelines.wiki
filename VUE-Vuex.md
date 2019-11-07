# VUE Vuex

1. Install Vuex w/ ```yarn add vuex```
2. Create store folder and store.js
```javascript
// sotre.js

import Vue from 'vue';
import Vuex from 'vuex';

Vue.use(Vuex);

export const store = new Vuex.Store({
    // Central storage is all located here in the store object param
    state: {
        counter: 0
    }
})

// main.js
import { store } from './store/store';

// Vue root instance
new Vue({
    el: '#app',
    store,
})
```

- You can then access the store in components like this
```javascript
this.$store.state.counter++;
```

- Subscribe to updates in other components by ```computed``` property of Vue instance.
```javascript
computed: {
    counter() {
        return this.$store.state.counter;
    }
}
```

### Getters
```javascript
export const store = new Vuex.Store({
    // Central storage is all located here in the store object param
    state: {
        counter: 0,
        getters: {
            doubleCounter: state => {
                return state.counter * 2;
            }
        }
    }
})
```
- Access getters in component
```javascript
this.$store.getters.doubleCounter;
```

- Map getters to property
In component:
```javascript
import { mapGetters } from 'vuex';
export default {
    computed: mapGetters([
        'doubleCounter',
        'stringCounter'
    ])
}
```
- You can also map getters to props with different names by passing an object
In component:
```javascript
import { mapGetters } from 'vuex';
export default {
    computed: mapGetters({
        myFirstCounterProp: 'doubleCounter',
        mySecondCounterProp: 'stringCounter'
    })
}
```
- With destructuring you may mix in your own computed props w/ mapGetters function result. Always use the following setup:
```javascript
import { mapGetters } from 'vuex';
export default {
    computed: {
        ...mapGetters({
            myFirstCounterProp: 'doubleCounter',
            mySecondCounterProp: 'stringCounter'
        }),
        myComputedProperty: () => 1
    }
}
```

### Mutations
```javascript
export const store = new Vuex.Store({
    // Central storage is all located here in the store object param
    state: {
        counter: 0,
        getters: {
            doubleCounter: state => {
                return state.counter * 2;
            }
        },
        mutations: {
            increment: state => {
                state.counter++
            },
            decrement: state => {
                state.counter--
            }
        }
    }
})
```

In component
```javascript
export default {
    methods: {
        increment() {
            this.$store.commit('increment')
        },
        decrement() {
            this.$store.commit('decrement')
        }
    }
}
```

- Map mutations to props
In component
```javascript
import { mapMutations } from 'vuex';
export default {
    methods: {
        ...mapMutations({
            increment,
            decrement
        }),
        myOwnMethod() {
            return this.$store.getters.doubleCounter;
        }
    }
}
```

- Migrations can only be syncronous (SYNC ONLY!)

### Actions
```javascript
export const store = new Vuex.Store({
    // Central storage is all located here in the store object param
    state: {
        counter: 0,
        getters: {
            doubleCounter: state => {
                return state.counter * 2;
            }
        },
        mutations: {
            increment: state => {
                state.counter++
            },
            decrement: state => {
                state.counter--
            }
        },
        actions: {
            increment: context => {
                context.commit('increment');
            },
            decrement: ({ commit }) => {
                setTimeout(() => {
                    commit('decrement')
                }, 1000);
            }
        }
    }
})
```

- Always use actions when possible
In component
```javascript
import { mapActions } from 'vuex';
export default {
    methods: {
        ...mapActions({
            increment,
            decrement
        }),
        myOwnMethod() {
            return this.$store.getters.doubleCounter;
        }
    }
}
```

- You can dispatch actions directly to the store
```javascript
increment(by) {
    this.$store.dispatch('increment', by);
}
```

- You may use payloads in your actions
```javascript
export const store = new Vuex.Store({
    // Central storage is all located here in the store object param
    state: {
        counter: 0,
        getters: {
            doubleCounter: state => {
                return state.counter * 2;
            }
        },
        mutations: {
            increment: (state, payload) => {
                state.counter += payload.by
            },
            decrement: (state, payload) => {
                state.counter -= payload.by
            },
        },
        actions: {
            increment: (context, payload) => {
                context.commit('increment', payload.by);
            },
            decrement: ({ commit }, payload) => {
                setTimeout(() => {
                    commit('decrement', payload.by)
                }, 1000);
            }
        }
    }
})
```

- PAYLOAD may be single argument only (store different values in payload as an object)

#### Two-way binding w/ Vuex
- Computed properties may have getters and setters. Such computed properties are defined as an object

```javascript
computed: {
    value: {
        get() {
            return this.$store.getters.value;
        },
        set(value) {
            this.$store.dispatch('updateValue', value);
        }
    }
}
```

- ^ This way v-model on inputs will work as intended with the central Vuex state.

### Modularizing Vuex project
```yaml
folder structure:

  - store
  - modules
    counter.js
    value.js
  actions.js
  getters.js
  mutations.js
  store.js
  types.js
```

- Each module is one state value.

counter.js
```javascript
const state = {
    counter: 0
}

const getters = {
    // getters here
}

const mutations: {
    // mutations here
}

const actions: {
    // actions here
}

export default {
    state,
    mutations,
    actions,
    getters
}
```

- You may then mix in different modules to the store via ```modules``` property on Vuex.Store entity

```javascript
// store.js
import counter from './modules/counter';
export const store = new Vuex.Store({
    // ...store declaration
    modules: {
        counter
    }
})
```

- You may outsource some actions to actions.js file
```javascript
// actions.js
export const updateValue = ({ commit }, payload) => {
    commit('updateValue', payload);
}
```
Then in store.js:
```javascript
// store.js
import * as actions from './actions';

```
- The same is applicable for getters & mutations
- You can also split each module by the same approach into actions.js, getters.js & mutations.js

<hr>
- You may define action types as you did in React
types.js
```javascript
// types.js
export const DOUBLE_COUNTER = 'counter/DOUBLE_COUNTER'
export const CLICK_COUNTER = 'counter/CLICK_COUNTER'
```

```javascript
// counter.js
import * as types from '../types';
const getters = {
    [types.DOUBLE_COUNTER]: state => {
        return state.counter * 2
    },
    [types.CLICK_COUNTER]: state => {
        return state.counter + ' Clicks';
    }
}
```

In component:
```javascript
// component.js
import { mapGetters } from 'vuex';
import * as types from '../store/types';
export default {
    computed: {
        ...mapGetters({
            doubleCounter: types.DOUBLE_COUNTER,
            stringCounter: types.CLICK_COUNTER
        })
    }
}
```

- ^ You can do the same not only for getters, but for mutations and actions as well.