# RUMA STYLES — сайт + админ-панель

Папка готова для Vercel. Node.js компьютерде КЕРЕК ЭМЕС.

- `/`        — дүкөн (азырынча үлгү товарлар менен)
- `/admin`   — админ-панель (Supabase менен иштейт)

## Жүктөө
1. GitHub'та жаңы репозиторий түзүңүз (Private тандаңыз).
2. "Add file → Upload files" аркылуу ушул папканын ичиндеги БААРЫН жүктөңүз
   (admin, vendor, index.html, logo.png, vercel.json), "Commit changes".
3. vercel.com → Add New → Project → репозиторийди тандаңыз → Deploy.
   Framework Preset: Other. Build Command жана Output Directory бош калтырыңыз.
4. Сайт даяр: https://<ат>.vercel.app/admin

## Админ катары кирүү
Supabase → Authentication → Users → ошол колдонуучунун email жана паролу.
Колдонуучунун UUID `admin_users` таблицасында болушу керек (SQL файлда бар).
