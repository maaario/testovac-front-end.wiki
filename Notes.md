## Installation
1. Install CPython 2.7, virtualenv, postgres
2. Create postgres user and database, both with name `testovacfront`
3. `virtualenv env-testovac`
4. `. env-testovac/bin/activate`
5. `git clone git@github.com:maaario/testovac-front-end.git`
6. `cd testovac-front-end`
7. `pip install -r requirements.txt`
8. `./manage.py migrate`
9. `./manage.py createsuperuser`
10. `./manage.py runserver`

## Save and load database to/from fixture for testing
```
./manage.py dumpdata auth news results sites submit taggit tasks wiki --indent=2 > ../test-content.json
./manage.py loaddata ../test-content.json
```
## Database reset
```
DROP DATABASE testovacfront;
CREATE DATABASE testovacfront;
ALTER DATABASE testovacfront OWNER TO testovacfront;
```

## Update translations
1. `./manage.py makemessages --locale sk`
2. translate
3. `./manage.py compilemessages`

## Add new feature
1. Create new branch: `git checkout -b <branch-name>`
2. Code new feature
3. Push changes to branch
4. Rebase to master and resolve conflicts: `git checkout master; git pull; git checkout branch-name; git rebase master`
5. Open PR in github

## Server instance management
restart: `touch wsgi.py`

if staticfiles were updated: `./manage.py collectstatic`