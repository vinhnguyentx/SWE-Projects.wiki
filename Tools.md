##Front-End

### Bootstrap

Bootstrap (getbootstrap.com/)  
jQuery (jquery.com/)

In order for Bootstrap and jQuery to work they will need to be added to the DOM using either CDN or downloading them and referencing them through a file path.

CDN:

    <!-- Latest compiled and minified CSS -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css"
    integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">

    <!-- Optional theme -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap-theme.min.css"
    integrity="sha384-rHyoN1iRsVXV4nD0JutlnGaslCJuC7uwjduW9SVrLvRYooPp2bWYgmgJQIXwl/Sp" crossorigin="anonymous">

    <!-- Latest compiled and minified JavaScript -->
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-
    Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>

FILE PATH:

    <!-- Bootstrap Core JavaScript -->
    <script src="static/js/bootstrap.js"></script>
    <script src="static/js/bootstrap.css"></script>

Bootstrap can also be downloaded using Bower or npm.

    $ bower install bootstrap
    $ npm install bootstrap@3

jQuery can also be downloaded directly or added using CDN.

The website’s structure is based on the four pillars, which consist of Gods, Heroes, Creatures and Myths.  The main page has a carousel, that is dependent on a jquery.js file,  bootstrap.css, and bootstrap.js.  The user is able to scroll through the four different pillars and click on the heading to take them to the pillar tables that list all the individual gods, heroes, creatures, or myths. 

This header below is required for the custom bootstrap carousel.

    <header id="myCarousel" class="carousel slide"></div>

Individual items are added to the carousel using:

    <li data-target="#myCarousel" data-slide-to="1">Gods</li>

Background Images:

    <div class="item active">
       <!-- Set the first background image using inline CSS below. -->
          <div class="fill" style="background-image:url('static/img/zeus.jpg');"></div>
             <div class="carousel-caption">
                <h2><a href="/gods" style="color: white;">Gods</a></h2>
          </div>
    </div>

Make sure to use class=”fill” to fill the whole container and background-image to fill the container with the resource image.

The Users are also able to navigate the website through the navigation bar provided by Bootstrap.  The Navigation bar contains links to the main page, which is “Greek Mythology.”  The rest of the links will allow the user to navigate to the Gods, Heroes, Creatures, and Myths.  

Bootstraps custom navigation bar is instantiated using class=”navbar”

    <nav class="navbar navbar-inverse navbar-fixed-top" role="navigation"></nav>

Individual navigation endpoints can be added as list items and referenced using a file path.

    <ul class="nav navbar-nav">
       <li>
           <a href="/static/gods.html">Gods</a>
       </li>
    </ul>

To display the individual gods, heroes, creatures, and myths we have used Bootstrap’s grid layout system.  Bootstrap works by letting the developer set containers, rows, and columns.  Containers set your sites content and help to align the grid system.  Rows are horizontal groups of columns that align your columns properly.  Columns indicate the number of columns you want to set in a row out of a possible 12 columns. 

In this case we are setting two columns of size 8 and 4.

    <div class="container">
      <div class="row">
         <div class="col-sm-8">
            One
         </div>
         <div class="col-sm-4">
            Two
         </div>
      </div>
    </div>

The individual detail pages also use bootstrap list group to display Info found in the columns of a specific hero, god, creature, or myth.  List groups require class=”list-group” and individual headers and text values are add to <header> and <p> elements wrapped in an <a> element.

    <div class="list-group">
       <a href="#" class="list-group-item list-group-item-action">
          <h5 class="list-group-item-heading">Type</h5>
             <p class="list-group-item-text">Giant</p>
          </a>
    </div>
    
### React

https://facebook.github.io/react/

We are using React to design our interactive UI portion of our website.  Our website is using React to to display a standard Navigation bar across all pages and an interactive Table that displays attribute data for all four pillars of our project.  

React can be installed with npm.

     npm install --save react react-dom

If you are using a CDN react and react-dom can be installed by the distribution folder below.

    <script src="https://unpkg.com/react@15/dist/react.js"></script>
    <script src="https://unpkg.com/react-dom@15/dist/react-dom.js"></script>

In order to write react components you will need to use ES6 and JSX in your JavaScript files used to render a component.  These will need to be compiled into ES5 so that they can be displayed in browser.  Babel is recommended to be used as the compiler to ES6 to ES5.  Babel can be installed using npm.  For our purpose we have decided to just download the standalone version of babel and src it in our DOM. 

    <script src="/static/js/babel-browser.min.js"></script> 

The simplest way that a React component can be rendered is by using ReactDOM.render().  Lets say this code is found in a root.js file.

    ReactDOM.render(
      <h1>Hello, world!</h1>,
      document.getElementById('root')
    );

The 'root' element seen in getElementById() is the the name of an id set in an html element, such as div.  This id would be set in a html file and the js or jsx file containg the above code would be sourced in using to that html page.  The code below would be in a index.html file.

    <body>
        <div id="root"></div>
        <script type="text/babel" src="/static/js/.js"></script>
    </body>

The html element observed in root.js would then be rendered inside the the div element containing id='root' in the index.html file.  

If you are going the route of using npm and a bundler,such as bower or webpack, you will need to install babel-preset-react and babel-preset-es2015 and enable them in the .babelrc file.


Side note about jsx or js:

If you are going to use a class inside any of the html elements inside a js or jsx file, class will have to be replaced with className.  Otherwise the styling will not be applied to that element.  This becomes very important when trying to add Bootstrap styling to your html elements.  For example:

Change:

     <nav class="navbar navbar-inverse navbar-fixed-top" role="navigation">

To:

     <nav className="navbar navbar-inverse navbar-fixed-top" role="navigation">

If you are also attempting to add inline styling using the style attribute, this will have to be done in a very specific format for the styling to be applied when rendered. Style attribute should be applied as seen below.

     <div style={{marginTop: 50 + 'px'}}


### React Bootstrap Table

http://allenfang.github.io/react-bootstrap-table/index.html

To display our pillars data we used the a Bootstrap table developed using React.  The table has the ability to sort, filter, and search for data within the table. It also comes with the ability to paginate the data as well.  It's fairly easy to implement.  The only down side is that it is difficult to link items in the table to other pages.

The UMD build is available at:

    <script src="https://npmcdn.com/react-bootstrap-table/dist/react-bootstrap-table.js"></script>

or it can also be installed using npm:

    npm install react-bootstrap-table --save

It is rendered like any other React component using React.render()

    var products = [{
      id: 1,
      name: "Item name 1",
      price: 100
      },{
      id: 2,
      name: "Item name 2",
      price: 100
    };

    function priceFormatter(cell, row){
      return '<i class="glyphicon glyphicon-usd"></i> ' + cell;
    }

    React.render(
      <BootstrapTable data={products} striped={true} hover={true}>
          <TableHeaderColumn dataField="id" isKey={true} dataAlign="center" dataSort={true}>Product    ID</TableHeaderColumn>
          <TableHeaderColumn dataField="name" dataSort={true}>Product Name</TableHeaderColumn>
          <TableHeaderColumn dataField="price" dataFormat={priceFormatter}>Product Price</TableHeaderColumn>
      </BootstrapTable>,
      document.getElementById("app")
    );

The columns in the Table are being populated by the elements found inside the products based on the dataField value of the Table column that pairs to the key value pair of a products object.

###Reactable

http://glittershark.github.io/reactable

We have decided to use a different react table that is simpler to use and more customizable.  It can be installed using either bower or npm.  It also has the power to link all the values, filter, sort, and paginate.


##Back-End

The code to serve the pages is written in flask. In this phase one prototype, it serves static pages, however is designed in order to easily handle modification to dynamically creating pages using information from a database.

Currently the code has the following routes:

* /

    Serves the splash page
* /about/

    Serves the about page
* /gods/

    Serves the models page for gods
* /creatures/

    Serves the models page for creatures
* /myths/

    Serves the models page for myths
* /gods/<string:god>

     Takes an argument "god" and serves the html file with that name from the gods folder as specified in app.config['STATIC_GODS_FOLDER']. While file names are generally not case sensitive, and some of the files may have uppercase letters in their names, in the DB, names will be in lowercase, so when using the "god" argument, it is always converted to lowercase to promote this standard in later iterations. The argument "god" is taken in as a string, rather than path, as to avoid having any unintended directories being accessed. Will return a 404 if there is no file with the name specified.
* /heroes/<string:hero>

     Takes an argument "hero" and serves the html file with that name from the heroes folder as specified in app.config['STATIC_HEROS_FOLDER']. While file names are generally not case sensitive, and some of the files may have uppercase letters in their names, in the DB, names will be in lowercase, so when using the "hero" argument, it is always converted to lowercase to promote this standard in later iterations. The argument "hero" is taken in as a string, rather than path, as to avoid having any unintended directories being accessed. Will return a 404 if there is no file with the name specified.
* /creatures/<string:creature>

     Takes an argument "creature" and serves the html file with that name from the creatures folder as specified in app.config['STATIC_CREATURES_FOLDER']. While file names are generally not case sensitive, and some of the files may have uppercase letters in their names, in the DB, names will be in lowercase, so when using the "creature" argument, it is always converted to lowercase to promote this standard in later iterations. The argument "creature" is taken in as a string, rather than path, as to avoid having any unintended directories being accessed. Will return a 404 if there is no file with the name specified.
* /myths/<string:myth>

    Takes an argument "myth" and serves the html file with that name from the myths folder as specified in app.config['STATIC_MYTHS_FOLDER']. While file names are generally not case sensitive, and some of the files may have uppercase letters in their names, in the DB, names will be in lowercase, so when using the "god" argument, it is always converted to lowercase to promote this standard in later iterations. The argument "myth" is taken in as a string, rather than path, as to avoid having any unintended directories being accessed. Will return a 404 if there is no file with the name specified.
* /static/<path:folder>/<string:file>

     This serves all the static files within the static folder from a set number of directories. This time the folder is taken in as a path as there are some subfolders that may be accessed such as "/static/img/about/". In order to prevent extra directories from being exposed, there are a set of folders that are allowed to be accessed, these are
+ +     js

   contains the various javascript files that are public such as the bootstrap javascript and jquery
+ +     css

   contains the various cascading style sheets that are public such as the bootstrap css
+ +     fonts

   contains the various fonts that are public such as the bootstrap fonts
+ +     images

   contains all images from the site
+ +     images/about

   a subdirectory of images, contains the headshots for the about page
accessing any other folder within static or if a file does not exist it will return a 404 error.

The paths in app.config are created using os.path utils as within this group, there are a few of us who use windows computers and by using os.path we guarantee that paths will work betweens users.

##Data-Scraping

In order to scrape the data, we used HTTrack to download a local copy of Theoi.com which is our main source for content.

Using this local copy we used a python library BeautifulSoup with lxml parser to scrape data from the metadata in the pages and various tables with relevant information. This data is then pickled and later inserted into the database after some manual filtering.

On top of that we used urllib.request in order to pull data from DeviantArt's API by first searching using their RSS search, pulling the most popular deviation for that character, and then getting the display JSON information from their OEmbed API.

The DeviantArt RSS search returns a Media XML file which is parsed using BeautifulSoup and lxml-xml. the JSON is stored as a raw string, however as PostgreSql does allow JSON and JSONb column formats this is subject to change.

##Database Models

Using SQLAlchemy to allow the backend to communicate with the database was relatively easy. All we needed to to was to set up model classes that extended Model, set the `__tablename__` variable to the name of the table, and create fields of type Column with variable names that corresponded to the columns of the table. After configuring Flask to point to the correct database URI, we could easily do queries such as `God.query.all()`.

##Embedding-Media Services

We will be using DeviantArt's [oEmbed](https://www.deviantart.com/developers/oembed) service to embed pictures from DeviantArt into our website. We used Deviant art's RESTful API to grab the URL's of the images. The data that came out was similar to this.

    {
      "version": "1.0",
      "type": "photo",
      "title": "Cope",
      "url": "http://fc04.deviantart.net/fs50/f/2009/336/4/7/Cope_by_pachunka.jpg",
      "author_name": "pachunka",
      "author_url": "http://pachunka.deviantart.com",
      "provider_name": "DeviantArt",
      "provider_url": "http://www.deviantart.com",
      "thumbnail_url": "http://th03.deviantart.net/fs50/300W/f/2009/336/4/7/Cope_by_pachunka.jpg",
      "thumbnail_width": 300,
      "thumbnail_height": 450,
      "width": 448,
      "height": 672
    }


##Postgres Backend

The search relies on a PostgreSql backend and uses the search function provided by postgres to search for individual words and does a UNION of all the rows to provide a "or" resultset and an intersect of the all the rows in order to provide an "and" resultset.

    SELECT *
    FROM gods
    WHERE to_tsvector('english', name || ' ' || romanname || ' ' || power || ' ' || symbol || ' ' || father ||' ' || mother)  @@ to_tsquery('english', 'hera') 
    UNION 
    SELECT *
    FROM gods
    WHERE to_tsvector('english', name || ' ' || romanname || ' ' || power || ' ' || symbol || ' ' || father ||' ' || mother) @@ to_tsquery('english', 'zeus')

This query returns all rows from the Gods table where either 'hera' or 'zeus' appear, case insensitive and using standard English word boundaries, anywhere in the row.

to_tsvector() takes a string, in this case all the columns of the gods table concatenated into a single string, seperated by spaces. It then splits it into an easily searchable vector of lexemes, using standard english boundaries. to_tsquery() then queries the vector with a single search term. While this this function can take in boolean operators and quoted terms, in order to make the parsing and sanitizing searches easier on the python side, a decision was made to use single terms.

##RESTful API

An API is essential rules and tools that are used to build software. To document the API, we used apiary.io, which is saved on our Github. The apiary document displays how to grab information from the server and shows you how it would be displayed back if you GET data. We had to scrap all of our data so our API is not very extensive and it only grabs lists of all the models, or a name specific to a model. To access the API, we made it so that the extension greekmythology.me/api/{modelname} would return all the models and greekmythology.me/api/{modelname}/{specificname} to grab a certain object by name.

    greekmythology.me/api/{modelname}
    greekmythology.me/api/{modelname}/{specificname}