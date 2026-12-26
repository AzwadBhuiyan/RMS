# Revenue and resource monitoring for a university

A university project from 2022 (Independent University, Bangladesh). It turns ten thousand rows of class timetables into charts that answer management questions: which school brings in how much, which rooms stand half empty, and how large the classes are.

## What it does

- **Departments** upload the class list of a semester as a CSV file, or add a single class.
- **Management** picks a period and gets five reports with charts and tables:

| Report | Question |
|---|---|
| Semester-wise revenue | How did a school's revenue change from year to year? |
| Section allotment | How many classes of each size does every school run? |
| Unused resources | How many seats stay empty in each school? |
| Class size distribution | How many classes fall into each size range? |
| Schedule modification | How many classrooms would be needed with seven or eight time slots a day? |

- **An admin** creates the accounts.

Built with Laravel 9, MySQL and Chart.js. The data covers more than 10,000 classes. The names and numbers of the lecturers are replaced with made-up ones.

## Run it

You need PHP 8.0 or 8.1, Composer and MySQL.

```bash
git clone https://github.com/AzwadBhuiyan/RMS.git
cd RMS
composer install
cp .env.example .env              # then fill in your database details
php artisan key:generate
mysql -u root -p -e "CREATE DATABASE rms"
mysql -u root -p rms < rms.sql
php artisan serve
```

Sign in with `111` (admin), `222` (department) or `333` (management). The password is `1234`. A sample file for the upload is in [`public/csv`](public/csv).

## Looking back

This is student code from before I studied security, kept as it was. It is a good list of what to look for in a code review, so do not put it online:

1. **SQL injection.** Form fields are pasted straight into the queries, in the [account form](app/Http/Controllers/adminController.php), the [upload](app/Http/Controllers/departmentController.php) and every [report](app/Http/Controllers/higherAuthorityController.php). Laravel's query builder with bound values prevents it.
2. **No session after login.** The login only redirects. Anyone can open `/admin` directly.
3. **Passwords in plain text.**
4. **The upload accepts any file,** keeps its name and stores it in a public folder. A `.php` file would run on the server.
5. **The revenue formula is wrong.** It multiplies all students by all credits instead of adding up each class (students times credits), so the totals are far too high.
