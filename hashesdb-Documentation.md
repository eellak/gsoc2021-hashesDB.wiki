# Table of Contents

## [Standalone commands](#standalone-commands-1)
* [about](#about)
* [schema](#schema)
* [create](#create)
* [import](#import)
* [export](#export)
* [use](#use)
* [scan](#scan)
* [search](#search)
* [sql](#sql)
* [dbinfo](#dbinfo)
* [stats](#stats)
* [hash-functions](#hash-functions)
* [hash-is-available](#hash-is-available)
* [search-duplicates](#search-duplicates)
* [compare](#compare)
* [reset](#reset)
## [REPL Commands](#repl-commands-1)
* [exit](#exit)
* [threads](#threads)
* [unuse](#unuse)
* [status](#status)
* [save](#save)
* [rollback](#rollback)

***

All the following commands have an additional `-h` arguments, which prints a relative help message.

# Standalone Commands

## about

### Description
This command prints information about the program.

### Arguments
No arguments

### Examples
* Print information about the program

  `python parser.py about`

## schema

### Description
This command prints documentation regarding the database schema.

### Arguments
No arguments

### Examples
* Print documentation regarding the database schema

  `python parser.py schema`

## create

### Description
This command creates a hashesdb database at a given path. If the database specified already exists, the user has to allow overwriting with the use of the relevant flag argument.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

  * **--overwrite**:

    flag: allows the tool to overwrite other databases when it creates a new hashesdb database

### Examples
* Create a new hashesdb database named _test.db_:

  `python parser.py create -d test.db`

* Create a new hashesdb database named _test.db_, even if _test.db_ already exists:

  `python parser.py create -d test.db`  

## import

### Description
This command populates a hashesdb database with data imported from a folder.This folder should contain one file for each table of the database. Each of this files should contain data saved in a specified format.

### Arguments
  * **-d IMPORT_DATABASE_PATH, --database IMPORT_DATABASE_PATH, --db IMPORT_DATABASE_PATH**:

    path to the new hashesdb database (.db file)

  * **-f IMPORT_FOLDER_PATH, --folder IMPORT_FOLDER_PATH**:

    path to the folder from which the data will be imported

  * **-e IMPORT_FILE_FORMAT, --extension IMPORT_FILE_FORMAT**:

    Supported file formats: CSV, TSV, JSON, YAML, XML

### Examples
* Import data saved in CSV format into _test.db_.

  **Warning**: the folder _/home/gk314/Documents/csvtest_ should contain one file for each table of the database. This file should be named _TABLENAME.csv_, (for example: FILE.csv, HASH.csv, SCAN.csv ...).

  `python parser.py import -d test.db -f /home/gk314/Documents/csvtest -e csv`

## export

### Description
This command exports the data stored in the database. It creates a different file for each table and it save all the tables inside a folder. If the folder does not exist, it gets created, otherwise the overwrite flag must be used in order to delete the existing folder and create a new one.

### Arguments
  * **-d EXPORT_DATABASE_PATH,, --database EXPORT_DATABASE_PATH,, --db IMPORT_DATABASE_PATH**:

    path to the hashesdb database (.db file)

  * **-f EXPORT_FOLDER_PATH,, --folder EXPORT_FOLDER_PATH,**:

    path to the folder that will be created

  * **-e EXPORT_FILE_FORMAT,, --extension EXPORT_FILE_FORMAT,**:

    Supported file formats: TXT, CSV, TSV, JSON, YAML, XML

  * **--overwrite**:

    flag: allows the tool to overwrite other databases when it creates a new hashesdb database

### Examples
* Export _test.db_ in CSV format and save the produced .csv files inside a new folder located at a given path (for example: _/home/gk314/Documents/csvtest_):

  `python parser.py export -d test.db -f /home/gk314/Documents/csvtest -e csv`

* Export _test.db_ in JSON format and save the produced .json files inside an already existing folder located at a given path

  **Warning**: all the contents of the existing folder will be deleted

  `python parser.py export -d test.db -f /home/gk314/Documents/existingfoldername -e json --overwrite`  

## use

### Description
This command starts an interactive dialog (REPL) with the specified database in use. If no database exists at the given path, this command will attempt to create a hashesdb database at the given path, if it is possible.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

### Examples
* Start an interactive dialog (REPL) with _test.db_ as the used database:

  `python parser.py use -d test.db`

## scan

### Description
This command calculates the hash values of targets and insert them into the database.

### Authentication
In order to scan Github repositories or Gitlab projects, you will be asked to enter a personal access token.
If you want to avoid entering your token every time you want to scan something remotely, you can store your token in a txt file inside the `src` directory. The txt file should be named `github-token.txt` or `gitlab-token.txt` respectively.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

  * **-t TARGET [TARGET ...], --targets TARGET [TARGET ...]**:

    targets for which the hash value will be calculated
  
  * **-gh GITHUB_TARGET [GITHUB_TARGET ...], --github GITHUB_TARGET [GITHUB_TARGET ...]**:

    github repos for which the hash values will be calculated

  * **-gl GITLAB_TARGET [GITLAB_TARGET ...], --gitlab GITLAB_TARGET [GITLAB_TARGET ...]**:

    gitlab repos for which the hash values will be calculated

  * **-c HASH_FUNCTION_NAME [HASH_FUNCTION_NAME ...],**

    **--calculate HASH_FUNCTION_NAME [HASH_FUNCTION_NAME ...]**:

    hash functions which will be used for the hash value calculation

  * **-dw DOWNLOAD_LOCATION, --download-location DOWNLOAD_LOCATION**:

    path to location where remote targets will be downloaded to. default: current working directory

  * **-j THREADS_NUMBER, --jobs THREADS_NUMBER**:

    number of threads to be used. default: 1

  * **-r, --recursive**:

    allows recursive scanning the contents of directories

### Examples

* Scan a local file and store its SWHID, MD5 and SHA1 hashes in _test.db_:

  _Note: When scanning files, their SWHID is always calculated._

  `python parser.py scan -d test.db -t /home/gk314/Downloads/helloworld.py -c md5 sha1`

* Scan multiple local files and store their SWHID, MD5 and SHA1 hashes in _test.db_:

  `python parser.py scan -d test.db -t /home/gk314/Downloads/helloworld.py /home/gk314/Downloads/add.py -c md5 sha1`

* Scan a directory recursively and store SWHID, MD5 and SHA1 hashes in _test.db_:

  `python parser.py scan -d test.db -t /home/gk314/Downloads -c md5 sha1 -r`

* Sownload a Github repository at a specified location, scan it and store SWHID and sha256 hashes in _test.db_:

  `python parser.py scan -d test.db -gh  eellak/gsoc2021-hashesDB -c sha256 -dw /home/gk314/Documents -r`

* Sownload a Gitlab project at a specified location, scan it and store SWHID and sha256 hashes in _test.db_:

  `python parser.py scan -d test.db -gl  27772322 -c sha256 -dw /home/gk314/Documents -r`

## search

### Description
This command searches for files based on hash value and filename and then outputs results in a specified format. The results come from the natural JOIN between the tables FILE and HASH.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

  * **--hash [HASH_VALUE [HASH_VALUE ...]]**:

    search criterion: search for hash values

  * **--filename [FILENAME [FILENAME ...]]**:

    search criterion: search for filenames

  * **-o OUTPUT_PATH, --output OUTPUT_PATH**:

    path to output file, default: stdout (Supported file formats: TXT, CSV, TSV, JSON, YAML, XML)

### Examples

* Search in _test.db_ for file with filename _helloworld.py_ and print the results at the standard output:

  `python parser.py search --filename helloworld.py`

* Search in _test.db_ for files with filename _helloworld.py_ or _add.py_ and print the results at the standard output:

  `python parser.py search --filename helloworld.py add.py`

* Search in _test.db_ for files with filename _helloworld.py_ or _add.py_ and print the results in CSV format:

  `python parser.py search --filename helloworld.py add.py -o /home/gk314/Documents/myfolder/results.csv`

* Search in _test.db_ for files using hash values as search criteria:

  `python parser.py search --hash 2e2d9fbb106a1c7e3139ab98eb93d608 2e2d9fbb106a1c7e3139ab98eb93d608`

* Search in _test.db_ for files with filename _helloworld.py_ AND hash value 2e2d9fbb106a1c7e3139ab98eb93d608 and print the results in XML format:

  `python parser.py search --filename helloworld.py add.py --hash 2e2d9fbb106a1c7e3139ab98eb93d608 -o /home/gk314/Documents/myfolder/whatever.xml`

## sql

### Description
This command executes SQL queries (SELECT and DELETE statements only) on specified database and output results in a specified format. The results come from the natural JOIN between the tables FILE and HASH.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

  * **-q SQL_QUERY_STRING, --query SQL_QUERY_STRING**:

    an SQL query. The query must be encapsulated inside double quotation marks ("SELECT ...")

  * **-o OUTPUT_PATH, --output OUTPUT_PATH**:

    path to output file, default: stdout (Supported file formats: TXT, CSV, TSV, JSON, YAML, XML)

### Examples
* Execute a SQL query (SELECT or a DELETE statement) on _test.db_ and print the results at the standard output:

  `python parser.py sql -d test.db -q "SELECT * FROM HASH`

* Execute a SELECT query on _test.db_ and print the results in JSON format:

  `python parser.py sql -d test.db -q "SELECT * FROM HASH" -o /home/gk314/Documents/result.json`

## dbinfo

### Description
This command prints information regarding a particular database.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

### Examples
* Print information regarding the database _test.db_:

  `python parser.py dbinfo -d test.db`

## stats

### Description
This command prints statistics regarding a particular database.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

### Examples
* Print statistics regarding the database _test.db_:

  `python parser.py stats -d test.db`

## hash-functions

### Description
This command prints information about the available hash functions in a database.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

  * **--details**:

    prints detailed info about each hash function (size, fuzzy or not)

### Examples
* Print which hash functions are available in database _test.db_:

  `python parser.py hash-functions -d test.db`

* Print which detailed information about the hash functions that are available in database _test.db_:

  `python parser.py hash-functions -d test.db --details`

## hash-is-available

### Description
This command checks if a hash function is available in a specified database. If the hash function is not available, it suggests available hash functions with similar name.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

  * **-func HASH_FUNCTION_NAME, --hash_function_name HASH_FUNCTION_NAME**:

    the name of a hash function whose availability we are checking. 

### Examples
* Check if a hash function named 'md5' is available in the database _test.db_

  `python parser.py hash-is-available -d test.db -func md5`

## search-duplicates

### Description
This command calculates the hash values of a file and uses them Search for duplicates of it inside a specified hashesdb database. The results come from the natural JOIN between the tables FILE and HASH.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

  * **-f FILE_PATH [FILE_PATH ...], --files FILE_PATH [FILE_PATH ...]**:

    paths of files to look for in the specified database

  * **-o OUTPUT_PATH, --output OUTPUT_PATH**:

    path to output file, default: stdout (Supported file formats: TXT, CSV, TSV, JSON, YAML, XML)

### Examples
* Search inside the database _test.db_ for duplicates of the files _helloworld.py_ and _texts/notes.txt_ and print the results at the standard output

  `python parser.py search-duplicates -d test.db -f helloworld.py texts/notes.txt`

* Search inside the database _test.db_ for duplicates of the files _helloworld.py_ and _texts/notes.txt_ and print the results in CSV format

  `python parser.py search-duplicates -d test.db -f helloworld.py texts/notes.txt -o search_results.csv`

* Search inside the database _test.db_ for duplicates of the files _helloworld.py_ and _texts/notes.txt_ and print the results in JSON format

  `python parser.py search-duplicates -d test.db -f helloworld.py texts/notes.txt -o search_results.json`

## compare

### Description
This command performs similarity comparsion between fuzzy hash values.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

  * **-fuzzy FUZZY_HASH_FUNCTION_NAME**:

    fuzzy hash function which will be used for the similarity comparsion

  * **-ids HASH_ID [HASH_ID ...], --hash-ids HASH_ID [HASH_ID ...]**:

    hash ids that will be compared with each other. must be products of fuzzy hash function specified by the -fuzzy argument

### Examples
* This command compares fuzzy hash values with ids 12,13,14, stored in the HASH table of the database _test.db_. The hash values listed will be compared pairwise. All of them must be outputs of the ssdeep hash function.

  `python parser.py compare -d test.db -fuzzy ssdeep -ids 12 13 14`

## reset

### Description
This command resets a hashesdb database. It deletes all of its content and then it re-initializes it.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

### Examples
* Reset database _test.db_

  `python parser.py reset -d test.db`

# REPL Commands

You can begin a REPL dialog by either:

1. Beginning a REPL dialog with no used database
  
    `python parser.py`

2. Beginning a REPL dialog with _test.db_ as the used database
  
    `python parser.py use test.db`

In the REPL dialog, the standalone commands continue to work. However, the -d database does not exist anymore (with the exception of the create command). Instead, the user chooses the database he wants to use with the `use` command. Then, every command he executes through the REPL dialog is executed on the used database.

For example:

* Standalone command:

    `python parser.py hash-functions -d test.db --details`

* REPL dialog equivelant:

    `>> use -d test.db`

    `>> hash-function --details`

In the REPL dialog, the user has the opportunity to cancel unwanted changes with the `rollback` command. In order to make the changes permanent, the user has to execute the `save` command.

In addition to the standalone commands, the REPL dialog provides the following commands.

## exit

### Description
This command terminates the program.

## threads

### Description
This command sets an upper bound regarding the threads the programm can use.

### Arguments
  * **-j THREADS_NUMBER, --jobs THREADS_NUMBER**:

    number of threads to be used. default: 1

## unuse

### Description
This command results stop using the currently used database.

### Description
This command results stop using the currently used database.

## status

### Description
This command prints information about the current state of the app.

## save

### Description
This command commits unsaved changes to the database

## rollback

### Description
This command rolls back any changes to the database since the last call to 'save'.