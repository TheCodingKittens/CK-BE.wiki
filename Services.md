To easy development we separated each class into services that could easily be called upon to before any actions we need across the application. The services are as follows 

## Parser 
The Parser will use LibCST to interpret the python code the user will type into the User interface. After LibCST has converted the information we are to easily store in the DB and use it for various other puposes. 

## Executor 
The executor calls on the built in python method ```exec()```. It will execute each part of python code that has been passed to the Backend and return either errors of the successful execution with the relevant variables. We will then store this information in the database so they are easy accessible for future use. 

## Jupyter Executor 
To ensure we have the correct information we also execute the code in a Jupyter notebook cell. We found it easer for the user if the information is returned from a Jupyter Cell. 

## Node to Json
LibCST will output the information into various different nodes, we need to convert this information into Usable json data. We can then store and return this information in a more readable format to the user.   

## Node Nester
As the User might type quite complex commands and python code we need a service to ensure the nested nodes are created correctly and we can process the date in a useable format

## Edge Creator
The Edge Creator identifies the connection in-between each node, e.g ``` if a > 1: ``` & ```print("A is large") It will create models from the edges which can then be stored in the Database.

## Json to Source Code Convertor & Variable Transformer
These classes are primarily for converting information into useable formats. 


