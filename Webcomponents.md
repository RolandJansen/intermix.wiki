# Testing

By the time of writing this (9/9/18), there seems to be no way of testing intermix web components on the server. Jest uses jsdom as its default dom mock. Developer Domenic Denicola explains the problem ([whole discussion](https://github.com/jsdom/jsdom/issues/1030)):

> The fundamental obstacle is that jsdom shares constructors and their prototypes.
>
>This makes it basically impossible to implement a per-window custom elements registry, because the HTMLElement >constructor is shared between all windows. So when you do the super() call in your custom element constructor, the >now-running HTMLElement constructor doesn't know what window to look things up in. This sucks.

Honestly, I didn't get it but I tried out a few things and it all failed:

## jsdom-wc
A jsdom fork that should be able to mount web components. The components were there but the internal logic was not. I don't know if I missed something (the project has absolutely no documentation) but it didn't work.

## skatejs/ssr
This looked like exactly what I wanted since it is basically a replacement for jsdom that's suited for wc. However I found two major problems:

1. Newly created dom elements lack a lot of functions that are normally there (like `getElementById`). This is unconvenient but not a showstopper since it can be fixed by extending the `createElement` function like this:

                const createElOld = document.createElement.bind({});
                document.createElement = function(elName) {
                    const el = createElOld(elName);
                    el.getElementById = document.getElementById.bind(el);
                    return el;
                }

2. Elements that are created from text within `innerHTML` are parsed by a library called _parse5_. It normally works as expected but it seems to fail on HTML templates (attributes are gone after parsing). I use templates for the component markup (`template.innerHTML`) because it is more efficient than using `shadowDom.innerHTML`. Long story short: intermix components can't be rendered with skatejs/ssr.

## document-register-element
No results. Tried different things but no impact to the environment. Even more strange: `package.json` says that it's installed while I can't find it in the `node-modules` folder (I did `npm install` it). Loading via require doesn't throw but it returns `undefined`, wtf?.