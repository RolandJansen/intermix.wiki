=== Testing ===

The major problem with server side webcomponent tests is that you can't mount them into jsdom (jests default dom environment).

== Things I tried and sorted out (and why) ==

=== jsdom-wc ===
A jsdom fork that should be able to mount web components. The components were there but the internal logic was not. I don't know if I missed something (the project has absolutely no documentation) but it didn't work for me.

=== skatejs/ssr ===
This looked like exactly what I wanted and it does work with simple web components. However there are two major problems by the time of writing (9/8/18):

1. Newly created dom elements lack a lot of functions that are normally there (like `getElementById`). This can be fixed by extending the `createElement` function like this:

                const createElOld = document.createElement.bind({});
                document.createElement = function(elName) {
                    const el = createElOld(elName);
                    el.getElementById = document.getElementById.bind(el);
                    return el;
                }

2. Elements that are created from text with `innerHTML` beneath another element are parsed by a library called _parse5_. It normally works as expected but it seems to fail on HTML templates (attributes are gone after parsing). I use templates for the component markup because it is more efficient than using `shadowDom.innerHTML`. Long story short: intermix components can't be rendered with skatejs/ssr.