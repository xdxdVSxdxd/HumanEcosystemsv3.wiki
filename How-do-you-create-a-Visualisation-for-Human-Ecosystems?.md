1. [How to create a visualisation](#howtocreate)
2. [How to contribute a visualisation](#howtocontribute)

Here we will go over the process of creating visualisations for Human Ecosystems.

You can create visualisations in two ways:

1. create them on your own, as you wish, by invoking Human Ecosystems APIs at will and use the resulting data to create the visualisations

2. include the visualisations in Human Ecosystems, leveraging the platform and also making them available to others who might wish to use them, change them and, in general, act in the wonderful world of free and open source software

Obviously, wherever possible, we strongly advise you to use option 2. :)

Method 1 is simple:

1. Choose your favourite API endpoints within Human Ecosystems
2. Choose your favourite programming language which can perform HTTP calls and obtain and handle JSON data
3. Visualize :)

## <a name="howtocreate"></a> How to create an information visualisation within Human Ecosystems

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

In the visualisations folder under __webroot__, you can find a folder named **[test](https://github.com/xdxdVSxdxd/HumanEcosystemsv3/tree/master/webroot/visualizations/test)** which can be used to start off a new visualisation project more easily.

Simply duplicate the folder, rename it, and start coding.

Let's look at how it's made:

1. the **[index.ctp](https://github.com/xdxdVSxdxd/HumanEcosystemsv3/blob/master/webroot/visualizations/test/index.ctp)** file

As you can see, this is standard HTML/PHP code.

You might want to remember that it will be included into the default template for Human Ecosystems and, thus:

- it has no <head> or <body> declarations (because they are configured in the wider template)
- it uses Bootstrap, as all the rest of the page uses it (you can see it as the page uses the __row__, __col-__ and other CSS classes, to perform its layout).

In the PHP sections, you can use all the standard [CakePhp 3 commands which can be used in views](http://book.cakephp.org/3.0/en/views.html) (and so HTML helpers, database, etcetera).

You can see that the first section of the ctp file is dedicated to the breadcrumbs:

    <div class="row">
    	<div class="col-md-12">
    		<ol class="breadcrumb">
    		  <li><a href="../">Home</a></li>
    		  <li><a href="visualize">Visualizations</a></li>
    		  <li class="active">Test</li>
    		</ol>
    	</div>
    </div>

This is not only a good practice to be used in all your pages, but also helps you understand how your visualisation fits in to the wider Human Ecosystems context (where the other things are, where Home is, etcetera).

Also of note is this other component of the page:

    <div class="row">
    	<div class="col-md-12">
    		<div id="exporter" class="padded"><a href="javascript:exportdata();" class="btn btn-default"><span class="glyphicon glyphicon-save" aria-hidden="true"></span> EXPORT DATA</a></div>
    	</div>
    </div>

__It is a standard practice in Human Ecosystems to give access to the data which is used to generate the visualisations.__ Its is not only a good practice, but it also promotes reuse of the data and data accessibility and availability.

Whenever possible you should try to include the possibility to export data from all your visualisations.

2. the **[index.js](https://github.com/xdxdVSxdxd/HumanEcosystemsv3/blob/master/webroot/visualizations/test/index.js)** file

This is the JavaScript file that is used in your visualisation.

It can use jQuery, D3.js and Bootstrap features out of the box.

In the test template, a couple of items are worth noticing:

    function getUrlParameter(sParam)
	{
	    var sPageURL = window.location.search.substring(1);
	    var sURLVariables = sPageURL.split('&');
	    for (var i = 0; i < sURLVariables.length; i++) 
	    {
	        var sParameterName = sURLVariables[i].split('=');
	        if (sParameterName[0] == sParam) 
	        {
	            return sParameterName[1];
	        }
	    }
	}

This is a simple javascript function which allows you to extract parameters from the URL GET query string: **very** useful to configure your visualisation.

In the template, it is used here:

    var researches;
	var reserchesstring;

	$( document ).ready(function() {
	 
	 	reserchesstring = getUrlParameter("researches");
	        researches = reserchesstring.split(",");

	   	// prepare your javascript environment here
	   	// now that the document has loaded
	   
	   	// .. and then start to create your visualisation
	    doSomething();

	});

Here, in standard jQuery __$( document ).ready(function()__ (to start code execution when the page has loaded), we do:

    reserchesstring = getUrlParameter("researches");

to get the list of resources off the URL, and

    researches = reserchesstring.split(",");

to arrange them into a neat little array.

For example, in the ___doSomething()__ function, where the elaboration of the visualisation should begin, we could use these parameters to call our favourite API endpoints, and to use the data which is returned.

For example, in that function we could wish to call the API endpoint which gets the word cloud for researches, line this:

    function doSomething(){
        $.getJSON("../api/getWordCloud", { "researches" : reserchesstring , "limit" : limit , "language": language})
        .done(function(data){
        	var limit = 20;
        	var language = "it";
                console.log(data);
        })
        .fail(function( jqxhr, textStatus, error ){
            console.log(error);
        });
    }

In the example we would only be printing out the data to the javascript console, but we could be using it to create a visualisation, such as described [HERE](https://github.com/xdxdVSxdxd/HumanEcosystemsv3/blob/master/webroot/visualizations/word-cloud/index.js)

3. the **[index.css](https://github.com/xdxdVSxdxd/HumanEcosystemsv3/blob/master/webroot/visualizations/test/index.css)** file

This is simple: they are the custom CSS rules used in the template file.


## <a name="howtocontribute"></a> How to contribute a visualisation to the community

So you've just created a wonderful visualisation or example or new template for Human Ecosystems: **Great! Well Done!**

Wouldn't you like to make it available to others using the tools? You can and are **strongly** invited to do so: Human Ecosystems is used in schools, universities, research labs, citizen networks activist networks, city administrations and more, to bring data – and the human relations it represents – into public space, to promote new forms of citizenship, accessible research capabilities, and collaborative/participatory behaviours in all the population.

What you should do is to use **git** and **github** tools and facilities to contribute to the community.

So:

1. you cloned the Git repository for Human Ecosystems v3
2. you changed a bunch of things, created a few updates, maybe even fixed a couple of bugs and created a few improvements

Now what do you do?

There are a series of options:

1. if you are very passionate about the project, you can **ask to become a collaborator**: simply **write us at [our email address](mailto:xdxd.vs.xdxd@gmail.com)**

2. you can **use the [GitHub flow](https://guides.github.com/introduction/flow/)**, which would mean

    1. [create a branch](https://git-scm.com/docs/git-branch)
    2. change/add stuff and [create commits](https://git-scm.com/docs/git-commit)
    3. when you're ready, open a pull request (you can do it [HERE](https://github.com/xdxdVSxdxd/HumanEcosystemsv3/pulls) )
    4. discuss and review your code (in the Pull Request section)
    5. deploy the changes (through an actual [pull](https://git-scm.com/docs/git-pull) )
    6. [merge](https://git-scm.com/docs/git-merge) into the master branch

    7. That's it! __(it seems complicated at first, but it's very convenient and it allows to effectively keep track of changes, updates, to do multiple experiments at the same time and to only get the best out of them into the final code)__.

3. if you're lazy :)  you can also zip up the code of your visualisation and email it to us: if we see that it works and that it is something which could be useful to the community we'll include it for sure, and we'll give you full credit (and might ask you to become a contributor)

