---
layout: default
title: " Build a Real Python Application 🐍 "
date: 2026-12-01
---

Docker Compose enables us to quickly and efficiently spin up multiple containers from a single YAML file, and those containers talk to each other over the default network created when we run `docker compose up`.

*Now, does a Docker setup actually look like this "kwa ground"? Shoooooock 😁😁😁!!! (exclaims in Python 🐍).*

Today we'll build our own Python application and connect it to a MySQL database, request information from it and display the result. Now that's much closer to what a real-world Docker development environment looks like.

**Definitions**
* Flask : This is a python tool that receives requests from visitors to my website, processes them using python code and sends the response back to the browser.

* requirements.txt: List of python packages and dependencies that my application needs to run.

* Dockerfile: instructions that Docker follows to build the application, which can then be used to create and run a container. It also contains instructions for installing the Python packages listed.

Today, our .yaml file will contain `build` under services section because we'll be using a custom image rather than `image` which references an existing image from the official registry.

## Workspace and Python Dependencies

We shall create a new folder;

`mkdir Day5 && cd Day5`

###

Let's now create our `requirements.txt` file to tell Docker exactly which dependencies our app needs. (using nano editor)

`mysql-connector-python` is the tool that allows flask to communicate with the database.
`==` specifies the version.

![txt](requirements.txt.png)

## Python application

What do we expect from the python application?
It should:
* Start a Flask web  server and have a homepage.
* Connect to the database.
* Run an SQL query and display the data retrieved.

`nano app.py`

![app](app.py.png)

There are core parts of this code that enable the application to accomplish the above tasks;

* @app.route("/") ; basically tells Flask to run the function that's immediately below it when someone visits the homepage.( `home()`)
+ / represents the homepage.

* home(); contains the instructions on what happens when someone visits the page.

* os.environ.get(...); retrieves database connection details, such as password which are environment variables in the docker-compose.yml file.

* mysql.connector.connect(...); establishes the connection to the database.

* cursor.execute(...); runs the SQL query.

* app.run(...); allows visitors to access the application through the browser.

## Custom Dockerfile

Instead of 'pulling' an existing Apache image from the registry, we shall 'build' our own custom application image based on our Dockerfile instructions.

`nano Dockerfile`

![file](dockerfile.png)

`FROM` specifies the image to use.
`WORKDIR /app` creates a working directory.
`COPY` copies the requirements file into the image.
`RUN` installs the required python packages.
`EXPOSE` documents the app's port.
`CMD` tells Docker which command to execute when a container is started from this image.

## Compose File and Environmental Variables
The compose.yaml file contains the details of the two services( python app and the database) that we'll launch simultaneously using Docker compose.

`nano docker-compose.yaml`

![yaml](compose.yaml.png)

The python application will need to have access to the database details and how to access it. Where are these details located? 😃

Right here, in the docker-compose.yaml file in the environmental variables section;

DB_HOST: Tells Flask where the database is located.
DB_USER: Tells Flask which user account it should use to access the database.(username)
DB_PASSWORD: The database password.
DB_NAME: The name of the database.

We use `database` as the hostname because that's the name we gave to our MySQL service when we were defining our services. Since our default network has built-in DNS resolution, we do not need to track the container IP addresses.

## Persistent Database Storage
Customarily, when designing a system, as a rule of thumb we have to design for failure and reliability. What happens if a system failure warrants removing the containers or an authorized member of the team takes this action? 

By default, data in a container is temporary and is stored in the writable layer. To ensure that our data persists we use *Named Volumes*. These provide storage managed by Docker, allowing data to survive even when containers are removed or recreated.

This detail is simply added in our compose.yaml file.
![vol](volume.png)

`nano docker-compose.yaml`

`db-data` is the name of the Docker volume. (which we declare as db-data)
`/var/lib/mysql` is where MySQL stores it's files in the container.

A Bind mount (./:/app) links a pre-existing directory in my computer to a directory inside the container while a named volume(db-data:/var/lib/mysql) is a separate storage location mounted and managed by Docker.

## Compose up! 🚀

The moment of truth. Connecting all the puzzle pieces.

`docker compose up -d --build`

Yipeee!!!!!🤗🤗

![build](composeup.png)

## Webpage

Did everything work perfectly???

🐍Python + Docker + MySQL (http://localhost:5000)

![page](webpage.png)


## Container-to-container communication
Let's see what we actually have running now.

`docker compose ps`; shows the two services and their status.
`docker images`; shows the images we have.
`docker network ls`; shows the details of the default network created. Here it is called day5_default.
`docker volume ls`; shows the named volume.

![investigate](investigate.png)

`docker network inspect day5_default`; shows us the two containers that share the network(container section).

![network](networkcontainers.png)

## Clean up like a pro!

`docker compose stop`; stops my running containers but we can restart them later.
`docker compose down`; stops and removes the running containers, the default network and the temporary data in the writable layer.
`docker compose down -v`; stops and removes both the containers and the named volume permanently. All the data is lost too.

![cleanup](composedown.png)



