In order to use the functionality of this project you will need to have installed and running a MongoDB. 

# Why MongoDB
Well, MongoDB is a part of so called NoSQL DBs. Hence everything is a document, instead of tables. There is no implicit relations between the documents. There is no schema's to define the structure of DB. It's used primarily in Big Data. 

# Download MongoDB
1. Go to the following website https://www.mongodb.com/download-center#community .
2. Select the operating system under which the DB will running.
3. Click on the download button

# Install MongoDB
1. Run the .exe (or the executable file, it depends on the OS)
2. Select where to be installed.
3. Continue with the default settings.

# Post installation procedure
1. Go to your root directory (in UNIX-like OS that is of course / in Windwos C:\)
2. Create the following hierarchy **data/db**
3. Go to the installation directory and navigate to the MongoDB/Server/_<version>_/bin .
4. Run the mongod script or exe (again it depends on the running OS)

Now the MongoDB running on the default port 27017 on localhost and waits for the connections.