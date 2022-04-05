Welcome to the CK-BE wiki!

The backend of the this Project is a FastAPI + Redis Application similar to this Redis-OM Project [Redis-OM](https://github.com/redis/redis-om-python)

It will take the information from the frontend as a string, use a Parser such as LibCST to ensure the entered data is in a useable Python CLI format. The backend will return the relevant information so you are able to display the information in a usable and presentable format. 

The backend has been built with docker in mind so it can easily be run with docker-compose up. 