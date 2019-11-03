# VUE Routing

### Add Router to application

```
main.js
```

```javascript
import Vue from 'vue';
import VueRouter from 'vue-router';
import { routes } from './router.js';

const router = new VueRouter({
    routes: routes
})

Vue.use(VueRouter);

new Vue({
    el: '#app',
    router: router,
    render: h => h(App)
})
```

```
router.js
```

```javascript
import User from './components/User'
import Home from './components/Home'
export const routes = [
    { path: '/user', component: User }, // example.com/user
    { path: '', component: Home }, // example.com
]
```

### To insert a component of the router in another component, use built in ```router-view``` component.

<hr>

### Routing mode: Hash/History
- Use only history mode and configure Nginx to fallback to the app and not to the 404.
- By default, hash mode is inferred.
- To enable history mode, do the following:
```javascript
const router = new VueRouter({
    routes: routes,
    mode: 'history'
})
```

<hr>

### Links to routes
- Managed by ```router-link``` component which accepts ```to``` prop to setup target route.
- You may render the end-resulting link DOM element as any HTML tag you want.
- Active class is automatically added when the route is currently rendered on the page. You may customize the class Vue will assign via ```active-class``` prop.
- Throw in ```exact``` prop when you need the exact match of the route to trigger

```html
<li><vue-link to="home"></vue-link></li>
<vue-link to="home" tag="li" active-class="active"><a>Home</a></vue-link>
<vue-link to="/" exact>
```

<hr>

### Navigate with code
```javascript
export default {
    methods: {
        navigateToHome() {
            this.$router.push('/');
        }
    }
}
```

<hr>

### Dynamic params in routes
- To pass any dynamic piece in the path - add it with the column and a name to label it.

```javascript
export const routes = [
    {
        path: '/users/:id',
        component: User
    }
]
```

- You may access dynamic params via ```this.$route.params``` instance.
- You will need to watch for ```$route``` changes so that the state of the component which holds dynamic parameter updated each time the route obj is updated with new dynamic data.

```javascript
    export default {
        data() {
            return {
                id: this.$route.params.id
            }
        },
        watch: {
            '$route'(to, from) {
                this.id = to.params.id
            }
        }
    }
```

### Find out more at [official docs](https://router.vuejs.org/guide/essentials/dynamic-matching.html#reacting-to-params-changes)

<hr>

### Subroutes, nested routes
- Subroutes are declared as ```children``` property which is an array of subroutes.
```javascript
export const routes = [
    {
        path: '/users',
        component: User,
        children: [
            {
                path: ':id',
                component: UserDetails
            },
            {
                path: ':id/assets', // Will be rendered as /users/:id/assets
                component: UserAssets
            }
        ]
    }
]
```

> IMPORTANT!!!
> You need to create another ```<router-view/>``` component in the component where you are going to render your subroutes. In the example above this would be the ```User``` component.

<hr>

### Creating named routes and constructing dynamic links
```javascript
export const routes = [
    {
        path: '/users/:id/edit',
        component: UserEdit,
        name: 'userEdit'
```

> Dynamic links
```html
<router-link
    tag="button"
    :to="{ name: userEdit, params: { id: $route.params.id } }"
/>
```
> You may also pass object with configurations to the ```this.$router.push()``` method to redirect.

<hr>

### Query params
- You may pass query params in the route object notation. For example in ```:to``` binding

```html
<router-link
:to="{ name: 'userEdit', params: { id: 1 }, query: { locale: 'en', q: 100 } }"
/>
```

> Above will produce the following: ```example.com/users/1/edit?locale=en&q=100```


<hr>

### Multiple named router views
- Unnamed router is the default router
- You may pass names to the router views
```html
<router-view
name="header-top"
/>
<router-view/>
<router-view
name="header-bottom"
/>
```
- Then in your routes you are able to set component relation between router-view name & the component to render.

```javascript
export const routes = [
    {
        path: '',
        name: 'home',
        components: {
            default: Home,
            'header-top': Header
        }
    },
    {
        path: '/user',
        components: {
            default: User,
            'header-bottom': Header
        }
    }
]
```

> ^ This is useful to change layout of the app dynamically.

<hr>

### Redirection
- Redirection is configured via ```redirect``` prop in route

```javascript
export const routes = [
    {
        path: '/redirect-me',
        redirect: '/user'
    }
]
```
- You can also use route object notation
```javascript
export const routes = [
    {
        path: '/redirect-me',
        redirect: { name: 'user' }
    }
]
```

### Wildcard (catch-all)
```javascript
export const routes = [
    {
        path: '/regular-route',
        component: { name: 'home' }
    },
    {
        path: '*', // Register any route executed and redirect to home
        redirect: '/'
    }
]
```

> ^ NOTE that routes are checked in ORDER from top to bottom. Hence, if /regular-route was entered, wildcard will not trigger since the top one will trigger first.

> Another useful NOTE - You may animate switching between routes by simply wrapping the ```router-view``` element into the ```transition``` component.

### Custom scrolling control during navigation
- One simple use-case is to use saved position where user left the previous route so that the user does not need to scroll all the way down where he stopped

```javascript
const router = new VueRouter({
    routes,
    mode: 'history',
    scrollBehavior(to, from, savedPosition) {
        if (savedPosition) {
            return savedPosition;
        }
    }
})
```

<hr>

### Router guards

#### Global guards
**Method name - ```beforeEach()```**
```javascript
const router = new VueRouter({
    routes,
    mode: 'history'
})
router.beforeEach((to, from, next) => {
    next(); // If you do not call next in the end, route will be blocked.
})
```

- next() call in the end will simply continue routing as usual
- next(false) will force user to stay on his current route
- next('path') will redirect
- next({ path: '/' }) can also be used with route object notation

#### Route scoped guards (limited to specific route)
**Method name - ```beforeEnter()```**
```javascript
export const routes = [
    {
        path: '/regular-route',
        component: { name: 'home' },
        beforeEnter: (to, from, next) => {
            next();
        }
    }
]
```

#### Component scoped guards (limited to the component)
**Method name - ```beforeRouteEnter()```**
```javascript
export default {
    data() {
        return { one: 1 }
    },
    beforeRouteEnter(to, from, next) {
        if (SOME_GLOBAL_SHIT.isAuthenticated()) {
            return next();
        }
        return next(false);
    }
}
```

> IMPORTANT! While in this hook, the component itself is **NOT YET CREATED** so you cannot access the Vue instance in it.

#### Leave guards
> You may also use the same approach for guarding the leave possibility on routes. Simply replace the **Enter** part in methods with **Leave**, e.g. **```beforeRouteLeave()```**
> ^ Typical use-cases - some confirmations

<hr>

### Lazy loading stuff w/ Webpack
```javascript
const User = (resolve) => {
    require.ensure(['./components/user/User.vue'], () => {
        resolve(require('./components/user/User.vue'))
    }, 'bundle-group');
}
```