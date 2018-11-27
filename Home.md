# Instalation:

git clone git@github.com:svetlana-topalova/news-portal.git projectname
cd projectname
composer install

Create a database and inform .env
php artisan migrate --seed to create and populate tables.
Optional: import into database test.news.sql
