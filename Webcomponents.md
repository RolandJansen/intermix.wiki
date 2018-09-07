=== Testing ===

The major problem with server side webcomponent tests is that you can't mount them properly into any of the major virtual dom environments. The only good solution seems to be skatejs. It is a quite extensive framework with different components so it is hard to get used to it but it's worth the efford.

=== Install ===

[Bore](https://github.com/skatejs/bore) is an Enzyme-like testing utility built for the DOM and Web Components, that works both on the server and in browsers. Besides other things, [Val](https://github.com/skatejs/val) provides a default interface for creating real DOM.

    > npm install --save-dev @skatejs/val
    > npm install --save-dev @skatejs/bore