# Finding the domain name
So the first step that I took to create a live website, was to create an account on namecheap.com, and as a group, we had to decide what we wanted the domain name to be. We decided on greekmythology.me as a straightforward, simple name for our website, which would be a database of gods, heroes, creatures, and myths pertaining to greek mythology.  

# Setting up the server
Afterwards, we had to find a server to host our domain. We decided to use Digital Ocean, since our peers have told us that Digital Ocean would be a simpler server to set up than AWS. I created an account on Digital Ocean, and bought a droplet for five dollars a month that has 512MB of RAM, and 20GB of disk space. A droplet is just Digital Ocean’s name for a private server. To host the domain name from NameCheap to Digital Ocean, I had to point the custom DNS on NameCheap to the Digital Ocean name servers. Name servers are either computer hardware or a software server that provides network services, and in our case, it is hosting our domain name. So our NameCheap domain points to three digital ocean name servers: ns1.digitalocean.com , ns2.digitalocean.com, and ns3.digitalocean.com. Now since the domain is hosted on our server, we had to create a static html file so that a user can see a static page live. To access our server, we could log into it by using ssh to access the remote server. An ssh key had to be added to Digital Ocean first so that it provides more protection from other users. It was added in the settings on the Digital Ocean website.  

# Installing the web server software
From there, we had to install a web server software to handle browser requests from users. We had the option of choosing nginx or apache, and after a small amount of research, nginx sounds like the better option because it consumes less RAM, uses a better caching method, and serves pages better. There was also a DigitalOcean documentation that assisted us on setting up Flask for our server through nginx, which I will go into later. To install nginx, I had to run the command line, “sudo apt-get install python3-pip python3-dev nginx”. After nginx is installed, there is a nginx.conf file in /etc/nginx that lets you point to a folder that will hold the first webpage that is called when the domain is entered in a browser. After setting up a basic “HelloWorld” html file inside /var/www/html (the folder that nginx points to), our first live website was uploaded onto the world wide web.  

# Installing the web framework 
The documentation for this step is here (https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-16-04).  

The problem however was that our website has to use Flask. Flask is a web framework that provides tools, libraries, and technologies that allow you to build a web application (http://pymbook.readthedocs.io/en/latest/flask.html). Essentially, web frameworks help developers work on less overhead, meaning there is less coding involved with HTTP methods, and Flask will handle browser requests from our server much more efficiently than if we had to handle it ourselves. There is some setup before we could run Flask on our server. First, I had to install a virtual environment, so that the Flask application could be isolated from other python files. To install a virtual environment, first install virtualenv on the command line by using “sudo pip3 install virtualenv”. The keyword pip3 just means that the package that is being installed is written in python, pip3 meaning it is for Python 3. Now we can create a folder in which our virtual environment will be contained in using the command line “virtualenv venv”, which creates a folder with a copy of Python and pip into the directory venv. The folder can be placed anywhere but you must remember the location for later purposes. To activate the virtual environment, the command line “source venv/bin/activate” must be entered, which will immediately prompt you that you are in a virtual environment by having a (venv)user@host:~/myproject$ update on the terminal. Now we can install Flask and Gunicorn in our virtual environment. Gunicorn (which stands for Green Unicorn) is a Python WSGI HTTP Server for UNIX systems. Gunicorn also handles HTTP requests alongside Flask, but handles more specific requests that is given to it whenever Nginx needs a certain HTTP request to be handled. While inside the virtual environment, Gunicorn and Flask can be installed with the common line “pip install gunicorn flask”. Afterwards we can create a Flask application using python. In this example, the flask program will I called myproject.py.  

    from flask import Flask
    app = Flask(__name__)  

    @app.route("/")
    def hello():
        return "<h1 style='color:blue'>Hello There!</h1>"  

    if __name__ == "__main__":
        app.run(host=‘0.0.0.0')  

It basically handles a request when the domain is accessed. While in the virtual environment, we can test if the Flask application is working by typing python myproject.py. This should now be hosted on the website in port 5000, so going to yourdomain:5000, will show the live Flask application. Now we want Gunicorn to interact with the application. To do so, we must create an WSGI (web server gateway interface) file, which is the standard protocol between a web server and a web application. We will import the instance from Flask and run it through the wsgi.py file. To test that Gunicorn is handling the request, run “gunicorn --bind 0.0.0.0:5000 wsgi:app”, which binds Gunicorn to that port, and see if the website is still live. To leave the virtual environment, just type “deactivate” on the terminal. 
Now we need to create a systemd unit file that will allow the operating system to start the Flask and Gunicorn processes whenever the server is online. We do this by going into the /etc/systemd/system/ directory and creating a .service file. In this case I named it myproject.service.
I will copy and paste the description of the .service file because I feel that the document did a good job on explaining what is being done in the file.
“Inside, we'll start with the [Unit] section, which is used to specify metadata and dependencies. We'll put a description of our service here and tell the init system to only start this after the networking target has been reached. 
Next, we'll open up the [Service] section. We'll specify the user and group that we want the process to run under. We will give our regular user account ownership of the process since it owns all of the relevant files. We'll give group ownership to the www-data group so that Nginx can communicate easily with the Gunicorn processes.
We'll then map out the working directory and set the PATH environmental variable so that the init system knows where our the executables for the process are located (within our virtual environment). We'll then specify the commanded to start the service. Systemd requires that we give the full path to the Gunicorn executable, which is installed within our virtual environment.
We will tell it to start 3 worker processes (adjust this as necessary). We will also tell it to create and bind to a Unix socket file within our project directory called myproject.sock. We'll set a umask value of 007 so that the socket file is created giving access to the owner and group, while restricting other access. Finally, we need to pass in the WSGI entry point file name and the Python callable within.
Finally, we'll add an [Install] section. This will tell systemd what to link this service to if we enable it to start at boot. We want this service to start when the regular multi-user system is up and running. With that, our systemd service file is complete. Save and close it now. “  

The file should look something like:
    [Unit]
    Description=Gunicorn instance to serve myproject
    After=network.target  

    [Service]
    User=root
    Group=www-data
    WorkingDirectory=/var/www/html/SWEGods
    Environment="PATH=/var/www/html/SWEGods/venv/bin"
    ExecStart=/var/www/html/SWEGods/venv/bin/gunicorn --workers 3 --bind unix:myproject.sock -m 007 wsgi:app  

    [Install]
    WantedBy=multi-user.target  

To start the Gunicorn service, type these two commands on the command line.  

    sudo systemctl start myproject
    sudo systemctl enable myproject  

Now we need to make Nginx communicate with Gunicorn whenever there are certain requests in the project directory. We first need to create a Nginx configuration file in the /etc/nginx/sites-available/ folder. On a side note, there is a default file in this folder that will be ran instead of your configuration file. To not let this happen, simply remove the default file, and your own file will be ran instead. I called the configuration file “myproject” and inside of it we want to tell Nginx to listen to port 80. The requests will also be used for our domain so we need to put the IP address of it in there as well. Now there needs to be a location block that will point to the folder where all the requests will be handled.
The file should look like this:  

    server {
        listen 80;
        server_name 162.243.101.214;  

        location / {
            include proxy_params;
            proxy_pass http://unix:/var/www/html/SWEGods/myproject.sock;
        }
    }  

Afterwards, we need to link the configuration file to a file in /etc/nginx/sites-enabled. To link files, just type sudo ln -s /etc/nginx/sites-available/myproject /etc/nginx/sites-enabled, so that any changes made in the sites-available folder, will be reflected in the sites-enabled folder. To check for syntax errors in the configuration file, type sudo nginx -t. To restart the Nginx process, type “sudo systemctl restart nginx” and to allow access to the Nginx server, type “sudo ufw allow 'Nginx Full’”. The website should now be live with Flask and Gunicorn running on the server!  

# Integrating Git
I added the ssh key of the server onto my GitHub settings so that I could pull the GitHub folder from the server. Afterwards I just pointed the .service file to the GitHub folder and created a Flask application inside of the GitHub folder so that the application could be ran from there. For now, to pull from Git, I manually ssh into the server and pull from there.  

# Installing PostgresSQL Database
First install postgres by running the command

    sudo apt-get install postgresql  

Then change the password to add more security.

    sudo passwd postgres
To now open up the postgres prompt, use:

    su - postgres

From the postgres prompt, you can create a new data base simply by typing:

    CREATE DATABASE databasename;

Now we want to make the database useful by have data in it. The database name that we created is 'greekmyths'. We added the models as our table. To create a table we first have to log into postgres by typing psql in the command line.

    psql

Now we login to the database.

    \c databasename

To show a list of tables, you can type in \dt

    \dt

Since there are no tables, you can make one. An example table would be like this.

    create table tablename(
      ATTRIBUTE1    TEXT      NOT NULL,
      ATTRIBUTE2    INT               , 
      ATTRIBUTE3    TEXT      NOT NULL,
    );

This creates a table with three attributes. The attributes can be of data type text, int, date, and much more. To find out more about data types in postgres, read [here](https://www.postgresql.org/docs/9.4/static/datatype.html). Since we had to scrap our own data, we had to manually populate our data in the database. For example, we set our data formatted like ATTRIBUTE1|ATTRIBUTE2|ATTRIBUTE3 in a text file. Postgres has a magical function called COPY, that will transfer the data from the text file over into the database in one line. 

    COPY tablename FROM 'file' using delimiter '|'

Now in a python file, as long as the module psycopg2 is imported to the file, we can connect to the database. An example connection would be.
 
    import psycopg2
    import sys
    import pprint

    def main():
            conn_string = "host='localhost' dbname='dbname' user='user' password='password'"
            # print the connection string we will use to connect
            print "Connecting to database\n ->%s" % (conn_string)

            # get a connection, if a connect cannot be made an exception will be raised here
            conn = psycopg2.connect(conn_string)

            # conn.cursor will return a cursor object, you can use this cursor to perform queries
            cursor = conn.cursor()

            # execute our Query
            cursor.execute("SELECT * FROM gods.attributes")

            # retrieve the records from the database
            records = cursor.fetchall()

            # print out the records using pretty print
            # note that the NAMES of the columns are not shown, instead just indexes.
            # for most people this isn't very useful so we'll show you how to return
            # columns as a dictionary (hash) in the next example.
            pprint.pprint(records)

    if __name__ == "__main__":
            main()

You can change localhost to be the ip address of whatever database server that you are trying to pull from. However that database must be listening to a specific user, or it can be any user if you want the database to be open to the public. The postgres.conf has to be edited to allow this to happen. Now you can pull data from the database!