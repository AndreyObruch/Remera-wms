ДОСЬЕ · Интеллектуальная система управления складом (WMS) v2.5
Обновлено: 07.12.2026 (итог дня). Закрыто: реанимация прода после 404 S3-артефакта (форс-пересборка пустым коммитом в master через bundled git GitHub Desktop); старое приложение Amvera remera-wms удалено владельцем — миграция на remera-wms2 закрыта полностью, прод подтверждён рабочим.
Ранее 08.11.2026: переезд на remera-wms2 (выделенный git Amvera, ветка master), внешний HTTPS-домен *.msk1.amvera.tech, PIN-роли в env (тестовые), sql.js WASM на jsdelivr; письмо Ольге по DocFlow отправлено.
Ранее 11.10.2026: сайт-презентация 5 стр., питч-дек website/pitch.html, печатный ИАР (буклет 8 стр. + паспорт 8 стр.), слайд 1 презентации ИАР.
0. ПРАВИЛА ЧАТА (ВШИТЫ КАЛЁНЫМ ЖЕЛЕЗОМ, ИЗМЕНЕНИЮ НЕ ПОДЛЕЖАТ)
Qwen присылает ровно одну команду или один файл за сообщение, затем ждёт ответ «готово».
Комментарии вокруг команды — не более 2 строк до и 2 строк после.
Формат файла: метка «создать» или «заменить», путь отдельным блоком для копирования, содержимое в блоке кода.
Файлы присылаются только новым полным содержимым; никаких дописок и правок на месте командами.
Если запрошен готовый файл для загрузки — присылается только содержимое файла.
Никаких лишних артефактов в репозитории без прямой команды.
Порядок работ: интерфейс → GitHub и Amvera → сценарий для OpenCode под командованием Qwen → LLM и база знаний.
Роли в работе: Андрей — фронтенд и MVP, Open Code — RAG и рутина, Qwen — логика, промпты, UX и приёмка, Алеся — решение по идее и визуалу.
Боевые инструкции Андрею: одно действие за сообщение, место выполнения указано явно, ожидание «готово».
Секреты (PIN) не пишутся в чат, репозиторий и скриншоты; единственные места — Amvera env (секрет) и блокнот Product Owner.
Дополнения: Commit+Push после каждого файла; досье обновляется файлом после каждого закрытого этапа; футер «📊 Заполненность ~X% | Сжатие».
1. ЦЕЛЬ — ДОСТИГНУТА (ядро + боевой контур + 1С + прогноз + упаковка к защите)
Работник: телефон → PIN → рапорт (15 сек). Директор: липкая очередь → «Провести/Отклонить» → остатки.
Бухгалтер: только чтение + CSV-экспорт. CSV ↔ 1С двусторонний (BOM \uFEFF). Аналитика: точка заказа (запас < 7 дней расхода).
Упаковано к защите 11.10: питч-дек 20 блоков, Agile-план, схема TO-BE с ИИ (LMS 21.09), сайт website/ (5 стр.), печатный ИАР, LINKS.md.
Новое направление 08.11: DocFlow — второй клиент того же конвейера (сканы → поля → сверка → дубли → очередь человеку → ERP → реестр за день).
2. АРХИТЕКТУРА
Прод: https://remera-wms2-andrey-obruch.msk1.amvera.tech (07.12.2026 — жив после форс-пересборки, подтверждён владельцем).
Старое приложение remera-wms и домен *.amvera.io УДАЛЕНЫ 07.12.2026 — запасного облачного контура больше нет; план Б = локальный node server.js + скриншоты/видео.
Хостинг: Amvera (контейнер Node.js 20, npm); запуск npm start → node server.js (Express, порт 80).
Источник кода: выделенный git https://git.msk1.amvera.ru/andrey-obruch/remera-wms2; GitHub-токены в UI Amvera не принимаются; сборка из ветки master → пуш git push amvera main:master; креды — логин/пароль кабинета Amvera.
S3-артефакты сборки Amvera живут ~месяц: после простоя контейнер падает с 404 HeadObject по старому ключу; лечение — пустой коммит + пуш в master («build started»); ретраи скачивания бесполезны.
Хранилище: /data (persistenceMount) → lib/blob-fs.js → wms2/state.json.
chat.html → /api/{auth,chat,approve,stock,import,export,analytics} + /api/health → lib/core.js (108 поз., DAILY_NORM, checkPin по env) + lib/store.js v17 → blob-fs.js → /data.
index.html (учебная БД v1, SQLite-WASM, locateFile → jsdelivr) — тренажёр; guide.html — руководство.
Сайт: website/{index,app,presentation,pdf,about}.html + website/pitch.html; единый тёмный стиль (#012032 / #f0b429 / #2dd4ea).
ИАР: iar/{iar-book,iar-site-book,iar-slides}.html (слайд 1 готов), iar/signature.png; PDF → website/files/; сборка headless Chrome --no-pdf-header-footer (Ctrl+C после «bytes written»).
ЛОКАЛЬНО: C:\Users\user\Projects\REMERA\Remera-wms; node server.js слушает :80 → http://localhost.
Git: системный git может выпадать из PATH; fallback — $env:LOCALAPPDATA\GitHubDesktop\app-*\resources\app\git\cmd\git.exe.
DocFlow (вне репо): C:\Users\user\Projects\DocFlow\Work\DocFlow_dlya_Olgi.md — отправлено Ольге 08.11.2026, ждём ответ.
3. ДАННЫЕ И ПРИНЦИПЫ КОДА
State: {version, stock, pending, movements, messages}; approve по sign; идемпотентность; защита от минуса;
import ≤ 2000 строк; export CSV (BOM \uFEFF); analytics: daysLeft=stock/norm, порог 7, recommended=norm*14−stock.
Принципы: Data-first; Security by default (try-catch на всех узлах); Zero-downtime fallback.
4. ENV (эталон)
Amvera env (этап «Запуск»): DIRECTOR_PIN, WORKER_PIN, ACCOUNTANT_PIN — сейчас тестовые (значения в досье не фиксируются); заменить на боевые перед реальным использованием.
ВАЖНО: env читаются при старте контейнера → после «Применить» обязателен рестарт (⟳), иначе checkPin даёт «Неверный PIN» при верном вводе.
PRIV_READ_WRITE_TOKEN / PRIV_STORE_ID не нужны.
5. ФАЙЛЫ (текущие версии)
server.js · amvera.yaml · lib/store.js v17 · lib/blob-fs.js · lib/core.js ·
api/{auth,chat,approve,stock,import,export,analytics}.js ·
js/{app,db}.js (db.js: locateFile sql.js → jsdelivr) · chat.html · index.html · guide.html ·
website/{index,app,presentation,pdf,about}.html · website/pitch.html · website/files/{iar-obruch.pdf, iar-site-passport.pdf} · website/*.jpg ·
iar/{iar-book,iar-site-book,iar-slides}.html · iar/signature.png ·
AGILE.md · make_agile.py · WMS_REMERA_Agile.xlsx · LINKS.md · DOSSIER.md.
Legacy: make_iar.py, iar-print.html, prezentaciya-wms-agile.html.
Вне репо: C:\Users\user\Projects\DocFlow\Work\DocFlow_dlya_Olgi.md.
6. СДЕЛАНО (все этапы)
Ремонт store/SDK → Фаза 1 → Фаза 2 → v14/идемпотентность → Фаза Б → UI-пакет → словарь 108 поз. → Фаза 4/4b (CSV) → Фаза 5a (точка заказа) →
21.09 Задание 4 + Agile-практика → 24.09 питч/xlsx/переезд репо → 26.09 миграция Vercel→Amvera → 09–10.10 сайт 5 стр. + печатный ИАР + паспорт + LINKS.md + слайд 1 ИАР →
08.11.2026: приложение remera-wms2 (Moscow-1) через выделенный git Amvera, пуш main:master, listening :80; внешний домен remera-wms2-andrey-obruch.msk1.amvera.tech; PIN в env + рестарт → вход по ролям работает; sql.js WASM cdnjs→jsdelivr; письмо Ольге по DocFlow →
07.12.2026: прод упал с 404 S3 (ключ 1794128142144 протух за месяц простоя); системный git не распознан → найден bundled git GitHub Desktop; пустой коммит 8c2f790 «chore: force rebuild after S3 archive 404» + push amvera main:master → «build started» → сайт жив;
07.12.2026 (итог): старое приложение remera-wms удалено владельцем; прод подтверждён «всё работает»; миграция закрыта полностью.
7. ИСТОКИ: ПЛАН → ФАКТ
БД: Turso → Vercel Blob → Amvera /data. Telegram-шлюз отклонён. Словарь 102→108. Роли +бухгалтер. API 5→7+health. CSV↔1С сверх плана.
Фаза 5 плана частично опережена (точка заказа); ABC-XYZ — Sprint 3. JWT — Sprint 3. Resend — Sprint 1.
8. УРОКИ (конденсат)
SDK latest + Redeploy without cache; Push после commit; NOT_FOUND = коммит не доехал; Env со следующего деплоя; идемпотентность от двойных кликов; битый JSON → defaultState;
большие вставки обрезаются → Ctrl+End и маркеры; кэш → Ctrl+Shift+R/инкогнито; TSV в Яндекс-таблицу один раз; xlsx только генерацией (openpyxl);
CSV для Excel → BOM \uFEFF; «Импорт БД» (v1) ≠ «Импорт CSV» (v2); Vercel→Amvera: Express + server.js + blob-fs.js; в amvera.yaml при npm хватает command: npm start;
PIN только runtime-env; SIGTERM в логах = штатный рестарт; Excel-локи ~$* в .gitignore; iframe-пути только того же уровня; headless Chrome: --no-pdf-header-footer, Ctrl+C;
подпись на тёмном: invert/hue-rotate/drop-shadow; Amvera UI не принимает GitHub-токены → только выделенный git; деплой из master → пуш main:master;
новый домен по умолчанию внутренний → нужен явный внешний HTTPS; env применяются только после рестарта контейнера; cdnjs нестабилен → jsdelivr; локально порт 80.
NEW 07.12: S3-артефакт протухает за простой (~месяц) → 404 HeadObject, ретраи не помогают; лечение = git commit --allow-empty + push в master;
системный git может пропасть из PATH → искать C:\Program Files\Git\cmd\git.exe, $env:LOCALAPPDATA\Programs\Git\cmd\git.exe, bundled git GitHub Desktop; вызов через & $g …;
долгий простой прода → перед демо проверять логи на 404 архива и делать форс-пересборку заранее.
9. ДОРОЖНАЯ КАРТА (осталось)
ПО ЖЕЛАНИЮ (перед реальным использованием): боевые PIN вместо тестовых (Amvera env → ⟳ рестарт).
DocFlow: ждём обратную связь Ольги (письмо 08.11.2026). По ответу запросить: архив сканов 6–12 мес. по Этапу 1, справочники SKU/контрагентов/договоров (Excel/CSV), правило «кто согласует что». До данных не кодить.
Октябрьский блок (слайды ИАР 2–8, PDF в LMS, защита 11.10): сроки прошли, статус в чате не подтверждён — архив плана, не выдавать за сделанное.
Sprint 1: guide.html под актуальный UI; email-сервис + верификация домена; api/notify.js. Sprint 2: QR-инвентаризация. Sprint 3: JWT + автопроводки + ABC-XYZ. Sprint 4: пилот и приёмка.
10. РИСКИ
Файловое хранилище без транзакций (ок для 2–3 пользователей); PIN = MVP (JWT в Sprint 3); v1 и v2 — разные миры;
простой прода → протухание S3-артефакта и 404 при следующем старте (митигация: форс-пересборка перед демо);
запасного облачного контура больше нет (старое приложение удалено 07.12) → план Б только локальный node server.js + скриншоты/видео;
хрупкость PATH/git на машине → fallback bundled git GitHub Desktop;
DocFlow зависит от данных заказчика (сканы/справочники) — без них оценка сроков = гадание;
октябрьские дедлайны прошли → не обещать задним числом.