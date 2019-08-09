The Video Query project uses [PostgresSQL](https://www.postgresql.org/) for it database needs. A default database is seeded and managed through [Django Migrations](https://docs.djangoproject.com/en/2.0/topics/migrations/).

To create and setup your database, perform the following steps:

1. Create a database named "**Video-Query**".  One can use a PostgreSQL management tool like pgAdmin, or within psql execute

```bash
CREATE DATABASE <database name>
```
Also, make sure the necessary environment variables are set, e.g. by sourcing a [secrets.sh file](https://github.com/PARC-projects/video-query-home/wiki/Api-Setup#secretssh).

2. Navigate to `..\video-query-api\src` and run the Django migrations. 
(Note: The makemigrations command is only needed if you change the models or
remove a migration after cloning our repository.)

```bash
python3 manage.py makemigrations
python3 manage.py migrate
```
or
```bash
python manage.py makemigrations
python manage.py migrate
```

3. Create a Django [superuser](https://docs.djangoproject.com/en/2.0/intro/tutorial02/#creating-an-admin-user)

```bash
python3 manage.py createsuperuser
```
or
```bash
python manage.py createsuperuser
```

4. Regardless if you are deploying in dev or production, run the following fixture to load lookup tables. 

```bash
python3 manage.py loaddata 1-lookups
```
or
```bash
python manage.py loaddata 1-lookups
```

### Loading Features

For more information on loading the database with video clip deep learning Features, please head on over to the [Video Query Algorithms wiki](algorithms).

### Development testing
For testing during development, we have provided various fixtures. The data in these fixtures represents a mix of queries, some that should execute without errors and others that should give different error states. These error states allow testing of whether the system is properly catching and reporting errors. You can seed this test data from our repository by executing the following:

```bash
python3 manage.py loaddata 2-dev-video 3-dev-search-set 4-dev-query 5-dev-results 6-dev-features 7-dev-video-clip
```  
or
```bash
python manage.py loaddata 2-dev-video 3-dev-search-set 4-dev-query 5-dev-results 6-dev-features 7-dev-video-clip
```  
[Expected "Existing Query" results using dev test fixtures](https://github.com/PARC-projects/video-query-home/wiki/Expected-%22Existing-Query%22-results-using-dev-test-fixtures)