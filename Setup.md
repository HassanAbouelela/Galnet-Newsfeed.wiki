## Requirements
Python\
All requirements in requirements.txt\
[Postgres database](https://www.postgresql.org/) (Just a very basic setup is required. More on that later.)

## Setup
If this is the very first time you are starting this program, you have to run "initalbuild.py". You need to provide it with:
1. Postgres host (localhost if it's a local install, IP if it is on a remote server) + port
2. User that the table will belong to. This user must have the create table permission.
3. Authentication method. This can be ssl, password, or password file.
4. Database to be used. (The user from requirement 2 must have access to this DB.)
5. (Optional) The default name for the table to be created is "Articles", but that can be customized using the table parameter. If it is changed from its default value, all instance of "Articles" in "articlesearch.py" must be changed to the new name.
6. (Optional - Not Recommenced) If you already have a table with all the required columns, you can pass in the name using the table parameter to add the articles. 


"autoinitialbuild.py" is a very basic setup script if you don't know how to do the previously mentioned steps. This will create a table on the machine it is run on. Postgres must be pre installed however. More details in the postgres section. If you use this file you will need: the "asyncio" module.

If you used the "autoinitialbuild.py" no further setup will be required, and the "articlesearch.py" will be ready to be run on the host machine.

More likely than not, you have not used this, customized your settings, or are running the script on a separate machine than the one the DB is on. In that case, you will have to customize the default options in the "connect" function in the "articlesearch.py" file.

## Postgres Setup
A [postgres](https://www.postgresql.org/) DB is required. At the very basic level, you have to have it installed. For customized setups, settings have to be adjusted in the "initalbuild.py" file and the "articlesearch.py" file. 