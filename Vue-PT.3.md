# VUE | Pt. 3

### Custom Directives
##### Directives lifecycle hooks
- bind(el, binding, vnode) > Once directive is attached
- inserted(el, binding, vnode) > Inserted in parent node
- update(el, binding, vnode, oldVnode) > Once component is updated (w/o children)
- componentUpdated(el, binding, vnode, oldVnode) > -//- w/ children
- unbind(el, binding, vnode) > Once Directive is removed

```javascript
Vue.directive('highlight', {
    bind(el, binding, vnode) {
        el.style.backgroundColor = binding.value;
    }
})
```

##### binding object
- binding.value - ```v-dir="value"```
- binding.arg - ```v-dir:arg="value"```
- binding.modifiers - ```v-dir.modifier```

##### Register custom directive locally

```javascript
// Vue instance
export default {
    directives: {
        localHighlight: {
            bind(el, binding, vnode) {
                // your dir logic here
            }
        }
    }
}
```

### Filters
**Filters** allow you to transform some data in the template syntax.

- Register filter locally in Vue instance:
```javascript
export default {
    // general stuff
    data() {
        return {
            text: 'Hello there!'
        }
    },
    filters() {
        toUppercase(value) {
            return value.toUpperCase();
        }
    }
}
```

**Using filters in template** - You may __pipe__ the value to the filter via pipe symbol - ```|```
```html
<p>{{ text | toUppercase }}</p>>
```

Output: HELLO THERE!

> @NOTE: Filters **DO NOT** transform the initial value in the data field. They run only for the output data in the template.

- Register filter globally:
```javascript
Vue.filter('myFilter', (val) => val.toLowerCase())
```

- You may chain filters.

```html
<p>{{ text | toUppercase | myFillter }}</p>>
```

- Filters are **BAD** for performance in most cases. For example it is terrific in **v-for** directive due to lots of unnecessary processing.
- Use **computed** properties as an alternative

### Mixins
**Mixin** is an object of a regular Vue instance exported from a JS file.

```javascript
// File: myMixin.js
export const myMixin = {
    data() {
        // ... some data
    },
    computed() {
        // ... some computed
    }
}
```

You may merge them in to the components via **mixins** property in the Vue instance which accepts an **array** of imported mixins as a value.

```javascript
import { myMixin } from './myMixin';
export default {
    // ... some stuff
    mixins: [myMixin]
}
```

- The owner instance (where you are passing **mixins** prop) has the **TOP-1** priority when merging mixin in. Mixin will never destroy anything.
- Lifecycle hooks are executed from all sources (mixin & root/owner instance) and mixin`s one will always be **FIRST**
