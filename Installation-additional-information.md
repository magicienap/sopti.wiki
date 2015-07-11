# Compilation

* If you are starting from the repository (not a distributed release), start with:
  ```bash
autoreconf --install
  ```

* The MySQL version can be removed in `Makefile.am:12`

# Installation

## Main program
1. Copy the file `sopti.conf.example` to `sopti.conf` in the same directory as the sopti executable and edit it according to the comments.

2. Create the file `semester.conf` with the current semester (e.g. `"A2015"` without the quotes)

3. Create the MySQL database (e.g. `CREATE DATABASE sopti;`).

4. Create the database structure with the db/empty.sql script:

  ```bash
mysql -h myhost -u myuser -p my_database < db/empty.sql
  ```

5. Download the course data:

  ```bash
cd data
./update
cd ..
  ```

6. Populate/update the SQL database:

  ```bash
cd db
./updatedb.pl
cd ..
  ```

7. (Optional) Import teacher data from XML files on polymtl.ca:

  ```bash
./update_courses_xml.sh
# Then create `teachers.csv`
./make_teachers_csv.sh
  ```

  You should also update the database (step 6) after that.

8. (Optional) Install cron jobs to run the steps 5-7 periodically.