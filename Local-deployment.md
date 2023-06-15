In order to keep the project platform-independent, docker container are used, while the frontend, backend and the database all run in their own you container.

## **Prerequisites**
You will need to have docker installed on your machine in order to run the container.\
When you are on **Windows** or **MacOS**, you only can install **Docker Desktop**. This will install the **Docker Engine**, a Linux VM, in which the container are executed, and a GUI.\
When you are on **Linux**, you can either install the **Docker Engine** directly or the whole **Docker Desktop**. Which one you want to use is up to you.

## **Options for local deployment**
docker-compose is used to deploy the project.\
To start the container, use `docker compose up` in the root directory.\
To stop the container, use `docker compose down`.\
While running, the container are accessible at the following addresses:
- **Frontend:** 0.0.0.0:4200
- **Backend:** 0.0.0.0:8000
- **Database:** 0.0.0.0:5432

When you edit the source code while the container are running, all changes are directly transfered inside the container. Therefor, you won't need to restart the container or even install any resources.\
This is the prefered way for the development.\
\
If, for whatever reason, you want to start the container separately, you'll need to change the settings.py in the backend to connect to the outdated sqlite3 database. Whether the container will work is not guaranteed.\
The frontend container on the other hand can be started with almost no downsides.\
\
If you only want to work on the backend and also don't want to use docker-compose, you will need to change the settings.py file too. On top of that, you will need to [setup a virtual environment](https://github.com/ampcc/coding-challenge/wiki/Virual-Environment-Setup) in order maintain compability.

## **Troubleshooting**
_My Docker Desktop won't start under Windows!_\
Docker under Windows needs the Linux subsystem to be updated. Besides that, you need to run Docker Desktop as admin.\
\
_Building a new container does not build an updated container after i made changes!_\
Due to the container mounting their source code as volumes, all changes should be inside the container right away. If, for whatever reason, you have changes that don't get transfered, you'll need to delete the current container with `docker compose down`. Then you'll need to delete the old images either with the Docker Desktop GUI or the terminal commands.\
Now docker builds completely new container.