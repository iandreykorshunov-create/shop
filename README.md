[Uploading README.txt…]()
Интернет-магазин
 Учебный проект: HTML + CSS + JavaScript, Node.js + Express, MySQL.

Возможности
 Каталог с поиском, фильтром по категории, сортировкой и страницами
 Корзина и оформление заказа (транзакция + проверка остатков)
 Регистрация и вход (пароли хранятся в виде хешей bcrypt, токен JWT)
 Админка для управления товарами (только для роли admin)

Структура проектаshop
 /shop
 ├── index.html
 ├── style.css
 ├── app.js
 ├── admin.html
 ├── admin.js
 ├── README.md
 ├── .gitignore
 ├── shop_db_backup.sql
 └── server/
          ├── server.js
          ├── package.json
          ├── .env           (не в Git)
          └── .env.example

Запуск
 Установите MySQL и Node.js (LTS)
Восстановите базу из бэкапа:
 mysql -u root -p -e "CREATE DATABASE shop_db;"
 mysql -u root -p shop_db < shop_db_backup.sql
В папке server скопируйте .env.example в .env и укажите свои данные:
 DB_HOST=localhost
 DB_USER=root
 DB_PASSWORD=ваш_пароль
 DB_NAME=shop_db
 PORT=3000
 JWT_SECRET=любая_секретная_строка
Установите зависимости и запустите сервер:
 cd server
 npm install
 npm start
Откройте index.html в браузере

Автор
 Коршунов Андрей Вадимович, группа Веб-25-1
