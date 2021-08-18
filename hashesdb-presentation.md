This is a wiki page in which I will present my work for the Google Summer of Code 2021 Final Evaluation. 

My work can be found in the [project's github repo](https://github.com/eellak/gsoc2021-hashesDB).

# Table Of Contents
* [Information](#information)
* [Description](#description)
   * [Features](#features)
* [Project Journal](#project-journal)
* [Usage](#usage)
* [Tests](#tests)
* [Documentation](#documentation)
* [Future Improvements](#future-improvements)
* [Challenges](#challenges)
* [Learning Outcomes](#learning-outcomes)
* [Conclusion](#conclusion)

# Information
* Student Name: Georgios
* Student Surname: Kosmas
* Mentor Name: Alexios
* Mentor Surname: Zavras
* GSoC Project Link: [hashesdb](https://summerofcode.withgoogle.com/projects/#5626446178942976)
* Github Repository: [eellak/gsoc2021-hashesDB](https://github.com/eellak/gsoc2021-hashesDB)
* Organisation: [GFOSS - Open Technology Alliance](https://summerofcode.withgoogle.com/organizations/4870958629781504/)

# Description

During the Google Summer of Code 2021 program I worked on developing **hashesdb**, a tool that makes it easier to create, maintain and search databases of hashes of files. hashesdb is a completely new project, so we began writing code from scratch. Therefore, my GSoC 2021 work product is all the code inside the [project's github repo](https://github.com/eellak/gsoc2021-hashesDB). The project's code is written in Python and we made sure it is meticulously documented.

## Features:
* Create a hashesdb database that manages hashes of files
* Calculate and store hashes of files that are saved locally
* Calculate and store hashes of files from Github repositories and/or Gitlab projects
* Search for hashes of files using filename and/or hash value as search criteria
* Search for duplicates of a file by calculating its hash values and looking for them inside the database
* Check if a file is stored in the [SoftwareHeritage](https://www.softwareheritage.org/) archive (using the SWHID hash)
* Execute SQL queries (intentionally restricted to SELECT and DELETE statements)
* Import data (Supported formats: CSV, TSV, JSON, YAML, XML)
* Export data (Supported formats: TXT, CSV, TSV, JSON, YAML, XML)
* Compare files using fuzzy hash functions such as ssdeep and tlsh
* Print statistics about the stored hashes
* Reset a hashesdb database
* Interact with the tool through standalone commands or through a REPL dialog

# Project Journal

During the coding period, I maintained a personal journal, in which I logged my daily progress. Keeping a journal proved to be really useful, since it helped me to stay on track and to objectively assess myself.

It is important to note that this journal describes what I worked on everyday locally on my computer. As a result, some commits may appear a few days later, since I may have not pushed them on Github at the same day I worked on them.

You can find the project's journal [here](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal).

# Usage

In order to download the required packages, run `pip install -r requirements.txt`

In order to use hashesdb, you have to download the repository's content, download the required packages, navigate to the `src` directory and run `parser.py` with the appropriate arguments.

hashesdb has been tested on Linux machines.

> **Note**: In case you encounter problems when installing the required packages (For example: _Command "python setup.py egg_info" failed with error code 1 in /tmp/pip-build-bubgz7cs/thoth-ssdeep/_):
>
> Try upgrading pip using: `python -m pip install -U pip` or `python3 -m pip install -U pip`.
>
> It is suggested that you use **pip 21.2.4** for the installation.

# Documentation
You can find extensive user documentation [here](https://github.com/eellak/gsoc2021-hashesDB/wiki/hashesdb-Documentation).

# Tests
You can run all the unit tests by running `test/run_tests.py`.

# Future Improvements
A list of ideas for future improvements:
* For each database, create a log in which the error messages will be saved
* Add SQL dump as possible format for the `export` command
* Replace [thoth-ssdeep](https://pypi.org/project/thoth-ssdeep/) and [tlsh](https://pypi.org/project/tlsh/) modules with [fuzzyhashlib](https://pypi.org/project/fuzzyhashlib/) module, when fuzzyhashlib's next version comes out. The current version (0.0.9) is supposed to be the last version written in Python 2. This module will provide a common interface for all the fuzzy hash functions. Additionally, it will provide support for the **sdhash** fuzzy hash function.
* Multi-threading implementation of the scan command
* Support for Bitbucket project scanning
* Add --quite and --verbose flags 

# Challenges 

* **Time Management**

    By far the biggest challenge I faced during the program was time management. Especially in the first phase of the program, during which I had to combine my semester exams with working on my project, I often struggled to meet my weekly goals. Fortunately, in the second phase of the program I was able to manage my time better. I focused full-time on the project and it was finally possible for me to enjoy the process without any external stress.

* **Version Control**

    Although I had used git previously, this is the first time I used it in such a large project. At the same time, this was the first time I had to collaborate with another person in a coding project. During the coding period, I faced difficulties in following good version control practices. Although I made an effort to make independent pull requests that resolved a single issue, there were times when I failed to do so successfully. Without a doubt, this made it difficult for my mentor to review my code.

* **Real-Life error handling**

    Writing software that will be used by other persons made me take error-handling much more seriously. At first, thinking about everything that could go wrong was hard for me. However, as time passed, I got used to handling errors correctly and printing informative error messages.
    

# Learning Outcomes

* **Advanced my comprehension of technical documents**

    During the coding period, I read documentation almost every day, in order to be able to use different modules. In more detail, I regularly had to refer to the official Python documentation, as well as the SQLAlchemy documentation. Additionally, I had to read documentation for the different API's that were utilized in this project (Github API, Gitlab API, SoftwareHeritage API). Reading documentation so often definitely improved my ability to quickly grasp the core concepts of a technical document and made it easier for me to efficiently extract useful information from a large documentation page. I believe that this experience made me a better developer, since understanding technical documents is a crucial part of software engineering. 

* **Improved my documentation writing skills**

    Knowing that the code I write will be read by my mentor and/or by future contributors to the project made me to try hard to write easy-to-read and easy-to-maintain code. Hence, I forced myself to write thorough comments and extensive docstrings for every function that I wrote. Through this process I got better at explaining technical concepts in written form.

* **Gained experience in Git**

* **Familiarized myself with SQLAlchemy**

# Conclusion

Overall, I am glad I participated in Google Summer of Code 2021, since this program gave me the opportunity to spend the summer honing my coding skills and gathering valuable experience. Participating in GSoC 2021 certainly helped me grow as a software engineer and motivated me to acquire new skills. I am really satisfied with the final result and I hope that my work will be useful for users around the globe. 

After my participation in GSoC, I intent to start getting more involved in the open source world. Particularly, I would love to contribute to large open source projects in the future. In this way, I will be able to benefit by collaborating with more experienced developers and at the same time I will be able to work on projects that have positive impact. Undoubtedly, Google Summer of Code played a major role in turning me into an aspiring open source contributor, since it helped me recognize how massive the open source community is and how crucial open source communities for users around the world.