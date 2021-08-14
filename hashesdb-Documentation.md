# hashesdb Documentation

## Table of Contents

* Stand-alone commands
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
* REPL commands
  * [exit](#exit)
  * [threads](#threads)
  * [unuse](#unuse)
  * [status](#status)
  * [save](#save)
  * [rollback](#rollback)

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

## import

## export

## use

## scan

## search

## sql

## dbinfo

### Description
This command prints information regarding a particular database.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

### Examples
* Print information regarding the database _test.db_:

  `python stats.py dbinfo -d test.db`

## stats

### Description
This command prints statistics regarding a particular database.

### Arguments
  * **-d DATABASE_PATH, --database DATABASE_PATH, --db DATABASE_PATH**:

    path to a hashesdb database (.db file)

### Examples
* Print statistics regarding the database _test.db_:

  `python stats.py stats -d test.db`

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
This command calculates the hash values of a file and uses them to search for duplicates of it inside a specified hashesdb database. The results come from the natural JOIN between the tables FILE and HASH.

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

  `python parser.py search-duplicates -d test.db -f helloworld.py texts/notes.txt -o search_results.json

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