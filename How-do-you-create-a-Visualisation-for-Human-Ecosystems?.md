Here we will go over the process of creating visualisations for Human Ecosystems.

You can create visualisations in two ways:

1. create them on your own, as you wish, by invoking Human Ecosystems APIs at will and use the resulting data to create the visualisations

2. include the visualisations in Human Ecosystems, leveraging the platform and also making them available to others who might wish to use them, change them and, in general, act in the wonderful world of free and open source software

Obviously, wherever possible, we strongly advise you to use option 2. :)

Method 1 is simple:

1. Choose your favourite API endpoints within Human Ecosystems
2. Choose your favourite programming language which can perform HTTP calls and obtain and handle JSON data
3. Visualize :)

## How to create an information visualisation within Human Ecosystems

In Human Ecosystems, visualisations are placed in the **[webroot/visualizations](https://github.com/xdxdVSxdxd/HumanEcosystemsv3/tree/master/webroot/visualizations)** folder.

Here, there are all the visualisations which are integrated in the platform, each with its own folder.

You can add another visualisation by simply adding another folder, and it will be made available on the platform (for example in the __Visualisation__ menu item when you access the platform).

Each visualisation must have at least these items:

- a __screenshot.png__ image file sized 800x400 pixels, to show users a preview of what your visualisation is like

- an __index.ctp__ file, which is basically a CakePhp template containing __HTML/PHP__ code to be appended into the main default HTML template for Human Ecosystems

- an __index.css__ file, which contains CSS definitions and rules which you need for your visualisation

- an __index.js__ file, which includes any JavaScript code you need for your visualisation

**Any other CSS (*.css), Javascript (*.js) file you include in your visualisation's folder will be automatically loaded and included, as well.** (so, for example, there is no need to link it explicitly in your __index.ctp__ file).

You also don't need to link these libraries and frameworks, if you use them in your visualisation, as they are automatically included in the platform, in their most updated versions:

- [jQuery](https://jquery.com/)
- [D3.js](https://d3js.org/)
- [Bootstrap](http://getbootstrap.com/)

You can just start using these platforms/frameworks in your javascript code, css, html, knowing that they are there.

### the Test template file

In the visualisations folder under __webroot__, you can find a folder named __**test**__ which can be used to start off a new visualisation project more easily.

Simply duplicate the folder, rename it, and start coding.
