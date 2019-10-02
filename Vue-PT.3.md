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