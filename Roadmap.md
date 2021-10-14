
![cliboa roadmap](https://github.com/BrainPad/cliboa/blob/master/img/cliboa_roadmap202110.jpg)

# Description of each items
* New Feature
  * Add PostgreRead and PostgreWrite
    * Complete PR, https://github.com/BrainPad/cliboa/pull/126
  * Add lazy load for environment.py
    * Add functionalities, lazy loading to environment.py
* Refactoring, Improvements
  * Refactor pipenv to poetry
    * pipenv is slow to install, so replace pipenv to poetry. However, pipenv scripts are useful so use them continuously.
  * Refactor several util classes to adapter classes
    * Regactoring targets: csv.py,file.py,ftp_util.py,gcp.py,gpg.py,http.py,sftp.py,sqlite.py
  * Delete deprecated logics
    * There are many deprecated logics, so delete them.
  * Integrate ETL error handling
    * Currently ETL error handling is not integrated, so unify error handling.
  * Refactor layer structure
    * Current layer structure is client->core->scenario->adapter->util. Modified structure is interface->core->scenario->adapter->util
  * Separate ETL processes to another pypi package
    * Separate ETL processing like cliboa.SftpDownload or cliboa.BigQueryWrite. @see https://github.com/cliboa
    * Refactoring scenario layer is necessary.
* CI/CD
  * Add black, isort check
    * Add black --check, isort -rc --check to CI
  * Add layer dependency check 
    * Add import-linter to CI
  * Add unit tests and make coverage higher
    * Make statement coverage higher than now
* Security
  * Update pypi packages with vulnabilities checked by GitHub
   