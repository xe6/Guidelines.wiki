# VUE | Pt. 2

### Some more directives

**v-if** directive - tells Vue whether to render (show) element or not.

```html
<p v-if="show">If data.show is true - you can see this!</p>
```

- Vue directly detach/attach elements (not just hiding them)

**v-else** directive - seeks for latest **v-if** and completes as true if the **v-if** directive has failed.

**v-else-if** directive

> The v-else-if, as the name suggests, serves as an “else if block” for v-if. It can also be chained multiple times:

```html
<div v-if="type === 'A'">
  A
</div>
<div v-else-if="type === 'B'">
  B
</div>
<div v-else-if="type === 'C'">
  C
</div>
<div v-else>
  Not A/B/C
</div>
```

- Similar to v-else, a v-else-if element must immediately follow a v-if or a v-else-if element.

<hr>

### Template elem.

```html
<template v-if="show">
<!-- SOME HTML HERE -->
</template>
```

Element ```template``` serves as a wrapper to use directives w/o actually rendering additional ```div```. The same as **React.Fragment** in _React.js_ 

<hr>

### And another directive(s). Unexpected, yeah?

**v-show** directive - actually is antonym to what **v-if** does. ```v-show``` tells Vue whether to **show** element or **hide** it (_leaving it in DOM_).

> DOES NOT DETACH IT FROM DOM

**v-for** directive - loop through the array and replicate the element on which **v-for** sits.

```html
<ul>
    <li v-for="ingridient in ingredients">
        {{ ingredient }}
    </li>
</ul>
```
- Access index:

```html
<ul>
    <li v-for="(ingridient, i) in ingredients">
            {{ ingredient }} {{ (i) }}
    </li>
</ul>
```

- Can be attached t a ```template``` to provide better sugar understanding

- You may write nested loops (```[{id:1, name: 's'}, {id: 2, name: 's'}]```)

- Iterate objects

```html
<ul>
    <li v-for="(value, key, index) in object">
            {{ key }} : {{ value }} ({{ index }})
    </li>
</ul>
```

- You may bind a key to an item in for-loop to ensure it is updated not by reference but the actual mutate is happening.

```html
<ul>
    <li v-for="(ingridient, i) in ingredients" :key="ingredient">
            {{ ingredient }} {{ (i) }}
    </li>
</ul>
```

###  Vue Instance
- You can have more than 1 Vue instance
- You can mutate the Vue instance from the outside
- **$refs prop** - similar to ref in _React.js_
> Keep in mind that such approach is not reactive. Changes may be overwritten. Try not to mutate elements through native DOM API.

```html
<h1 ref="myH1">Yo!</h1>
```

```javascript
// Some Vue stuff here
const h1Elem = this.$refs.myH1;
h1Elem.innerText = 'Lol! I can access native DOM API!';
```
- You can mount a HTML elem to the Vue instance (alternative to ```el```).
```javascript
const vm = new Vue({});
vm.$mount('#app');
```

- Create an own template on the Vue instance itself

```javascript
new Vue({
    template: '<h1>Hello!</h1>'
})
```

### Vue Instance Lifecycle
- new Vue()
- beforeCreate()
- // Initialize data & events
- created()
- // Compile tempate or el's template
- beforeMount()
- // Replace el with compiled template
- beforeUpdate() // Data changed, item is not yet re-rendered
- updated() // Data changed, item was re-rendered
- beforeDestroy()
- destroyed()

### Slots
**slots** allow to render children in a component.

```html
<MyComponent>
    <h1>Children!</h1>
    <p>Wow! Soo cool.</p>
</MyComponent>
```

Here is what happens in ```MyComponent``` component:

```html
<div>
    <slot></slot>
</div>
```

The ```slot``` HTML elem will render all HTML passed as child to parent.

@NOTE: MyComponent is a **child** in the example.

- Child component styling is applied to the data being passed in from outside.
- Parent styles are ignored (since the control flow is passed to the child).
- Named slots: you can name slots by ```slot``` attribute

```html
<MyComponent>
    <h1 slot="title">Children!</h1>
    <p slot="desc">Wow! Soo cool.</p>
</MyComponent>
```

```html
<div>
    <slot name="title"></slot>
    <slot name="desc"></slot>
</div>
```
- Unnamed slot is default one by Vue (Unassigned content will be rendered in the default slot)

<hr>

### Dynamic components

```html
<component :is="selectedComponent">

</component>
```

```javascript
new Vue({
// ... stuff
    data: () => ({
        selectedComponent: 'MyComponent'
    })
})
```

- While re-mounting dynamically, the actual component which was mounted is **DESTROYED/RECREATED**. Note that state data will be lost.

- You can override this behavior and keep the component alive.

```html
<keep-alive>
    <component :is="selectedComponent">
    <p>Default content</p>
    </component>
</keep-alive>
```

- To react to the change that indicates component was dynamically reloaded/re-mounted, we can use ```deactivated``` and ```activated``` lifecycle hooks.

```javascript
deactivated() {
    // Triggers when component is destroyed (switched-off)
}
activated() {
    // Triggers when component is rendered
}
```

### Forms

Use **v-model** to bind inputs to the actual properties in your Vue instance **data** object. That is how you handle form inputs.

```html
<input type="email" v-model="email"/>
```
**v-model** modifiers:
- **v-model.lazy** - Listen to onChange event instead of onInput. Allows to control binding so that data in Vue object is not instantly changed upon any minor change in the input itself.
- **v-model.trim** - Trims whitespaces on the beginning and the end of the string in the Vue data instance.
- **v-model.number** - Force convertation to the number

> @Useful_Note TextArea does not process Vue interpolation ( {{ someVar }} will not work in the textarea tag). Pre-population should be handled via **v-model** as well.

> @Useful_Note Binding two radio-button inputs via **v-model** to the same property unifies them into one radio-group.