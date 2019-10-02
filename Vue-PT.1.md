# VUE | Pt. 1

### DOM Interaction

- **this** keyword

**this** allows us to access the __Vue__ object generic properties (e.g. **data** or **methods**).

```javascript
new Vue({
    el: '#app',
    data: {
        title: 'Hello World!',
    },
    methods: {
        sayHello: function(args) {
            console.log(args); // methods can accept args as usual
            return this.title;
        },
    }
});
```

- **binding** attributes

You can't use curly braces ```{{ property }}``` in strings (HTML attrs., etc.). The following will **not** work:

```html
<a href="{{ link }}">Google</a>
```

> **v-bind** directive - tells Vue.js: Don't use regular HTML attribute, instead - **bind** it. Notice that we do not need double curly braces. It infers **Vue** mode automatically under the hood.
```html
<a v-bind:href="link">Google</a>
```
- Shorthand: ```:```

### What is a directive?
Directive - instruction which accepts some kind of argument and instructs **Vue** to process/render the content (HTML) with specific instructions.

> **v-once** directive - tells Vue.js: Render this piece/element only once and do not re-render with new data after DOM traversing goes deeper.

```html
<h1 v-once>{{ title }}</h1>
```

<hr>

Pure **HTML** is **not** processed/rendered in the **Vue** state. For example:
```html
<h1>{{ finishedLink }}</h1>
```

```javascript
new Vue({
    // > Generic stuff here
    data: {
        finishedLink: '<a href="https://gogle.com">Google</a>'
    }
})
```

-- Output:
```bash
$ <a href="https://gogle.com">Google</a>
```

> **v-html** directive - tells Vue.js: Render the following piece of data as **HTML**. Accepts property name as a param.

```html
<h1 v-html='finishedLink'></h1>
```

> **v-on** directive - tells Vue.js: Listen to something to receive event from our template. Accepts event as param. You can use any DOM events you wish.

```html
<button v-on:click="increase">Increment ++</button>
<p>{{ counter }}</p>
```

```javascript
new Vue({
    // > Generic stuff here
    data: {
        counter: 0,
    },
    methods: {
        increase: () => {
            this.counter++;
        }
    }
})
```

<hr>

### Events
- Access event data in handler func

```html
<p v-on:mousemove="updateCoordinates">Coordinates: {{ x }} / {{ y }}</p>
```

```javascript
new Vue({
    // > Generic stuff here
    data: {
        x: 0,
        y: 0,
    },
    methods: {
        updateCoordinates: (ev) => {
            this.x = ev.clientX;
            this.y = ev.clientY;
        }
    }
})
```

- Throw in custom args and access event arg as your last one.

```html
<button v-on:click="increase(2, $event)">Increment ++</button>
```

**$event** is a reserved keyword for event object representation.

- Event modifier - lets you stop propagation, prevent default, etc.

```html
<span v-on:mousemove.stop=""></span>
<span v-on:mousemove.prevent=""></span>
<!-- You can chain them! -->
<span v-on:mousemove.stop.prevent=""></span>
```

Modified is added after the event name separated by the dot ```.```

- Another example.

```html
<input type="text" v-on:keyup.enter.space="alertMe">
```

```javascript
new Vue({
    // > Generic stuff here
    data: {
        x: 0,
        y: 0,
    },
    methods: {
        aterMe: () => {
            alert('Alert!');
        }
    }
})
```

**enter** & **space** - are modifiers. We can listen to specific keys with this declarative syntax.

- In Vue mode you are able to execute simple JS expressions just like in **JSX**.

```html
<h1>{{ counter * 2 > 10 ? 'Greater than 10' : 'Lesser than 10' }}</h1>
```

- Two-way binding.

```html
<input type="text" v-model="name">
<h1>{{ name }}</h1>
```

```javascript
new Vue({
    // > Generic stuff here
    data: {
        name: 'Max',
    },
})
```

> **v-model** directive - tells Vue.js: Update both input and the actual Vue object reflecting the variable **name** to all other places where it is used in the code.

<hr>

### Computed

**Computed** prop of the **Vue** instance allows to define auto-computed variables in the **Vue** instance state.

```javascript
new Vue({
    // > Generic stuff here
    data: {
        name: 'Max',
    },
    computed: {
        output: () => {
            return 'Name: ' + this.name;
        }
    }
})
```

We can then access properties from **computed** object as normal **data** properties:

```html
<h1>{{ output }}</h1>
```

- Output:

```bash
$ Name: Max
```

- Computed properties will not re-render needlessly accross the application. We do not unnecessary re-calculate properties when they are defined in **computed** object.

- Computed props always need to run synchronously.

### Watch
**Watch** prop of the **Vue** instance to watch for properties in **data**.

As a key you set up a property name you want to watch, then as a value you specify a function which will be executed whenever the monitred variable changes. This allows you to react to changes in **data**.

> Note that it is best practice to use **computed** instead of watch whenever you can (due to performance).

- Watch properties can be run aynchronously.

```javascript
new Vue({
    // > Generic stuff here
    data: {
        name: 'Max',
    },
    watch: {
        name: (value) => {
            /* 
            @NOTE: Copying reference to Vue instance since we will
            interact with closure in setTimeout
            */  
            const vm = this; 
            setTimeout(() => {
                vm.name = ''; // Reset name after 2 seconds
            }, 2000);
        }
    }
})
```

- Note that we are not returning anything. We simply execute code with the **watch** object.
- You can even watch **computed** props.

<hr>

### Shorthands

1. Events (**v-on** directive): ```@click```
2. Bind (**v-bind** directive): ```:```

<hr>

### Dynamic CSS

- You can bind classes with ```:class``` directive which is basically ```v-bind:class=""``` shorthanded.

```html
<!-- HTML -->
<div 
    class="demo" 
    @click="attachRed = !attachRed"
    :class="{ red: attachRed }"
>
<div 
    class="demo"
    :class="color"
>
<div class="demo">
<input type="text" v-model="color">
```

```css
/* CSS */
.demo {
    color: #000;
}

.red {
    background: red;
}

.blue {
    background: blue;
}
```

```javascript
/* JS */
new Vue({
    // > Generic stuff here
    data: {
        attachRed: false,
        color: 'blue'
    }
})
```

- **:class** directive should accept a plain JS object with **keys** as class names and **values** as true/false whether to apply class or not.
- @NOTE: Initially set up classes (via **class** HTML attr. will be kept). Actually **Vue** will merge applied classes with initial ones.
- **:class** directive can also accept an array as classes (containing class variables, objects).

### Inline styles

- Use **v-bind** directive to assing dynamic inline styles to the element.

```html
<div class="demo" :style="{ backgroundColor: color }">
</div>
```

- **:style** directive accepts JS object as a styles object. Styles are defined as camel case (though is not obligatory, you can simply escape special characters).

