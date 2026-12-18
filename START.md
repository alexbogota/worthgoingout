# START: читать первым (короткая память проекта)
Обновлено: 18 декабря 2026 (возврат после паузы с 12.11). После каждой задачи обновлять этот файл. Не больше 60 строк. Длинное идёт в `docs/`.

## Что это
worthgoingout.com: сайт про затмения и метеорные потоки на английском («стоит ли выходить?»). Цель сейчас: хороший настоящий сайт для одобрения в партнёрских сетях (Viator напрямую, GetYourGuide через Travelpayouts, Unistellar на Awin). Соцсети заведены 12.11, постов пока нет. Black Friday не цель.

## Сейчас (14.12): с чего продолжать
- С 12.11 по 14.12 правок не было; ежедневный деплой всё это время проходил успешно, сайт жив.
- Для соцсетей готово: аккаунты (12.11, см. «Сделано после запуска»); набор оформления от 11.11 у владельца (`worth-going-out-social-kit`, варианты A/B/C, рекомендован B «diamond ring»; какой стоит на аватарах, уточнить); ключи для досок Pinterest в таблице claude.ai «Worth Going Out — Pinterest keywords» (21.11); темы и черновики постов даёт скилл `sky-story-scout` (8.12); 7 картинок пинов уже в `/pins/`.
- Порядок: 1) Bing: сайт добавлен 18.12, осталось проверить sitemap (п. 8 ниже). 2) Первые пины и посты: Pinterest первым (пин набирает показы неделями, начинать заранее); ближайший повод для постов: Квадрантиды в ночь на 2–3 января. 3) Заявки GetYourGuide и Awin. 4) Ключ для подписки (п. 9).

## Что работает
- Astro, статика. 20 страниц (24.10): `/eclipses/` (все затмения до 2030 и что видят 47 городов, `npm run calc` → `data/eclipses.json`, проверка с Википедией, Space.com, IGN, National Eclipse), страны 2027 `/eclipse-2027/spain|egypt|morocco/` (тексты в `data/eclipse-countries.json`), гайды `/guides/` (метеоры, очки для затмения, сияние и Kp; список в `src/lib/guides.ts`). Северное сияние `/aurora/` и 7 направлений (темнота по месяцам считает `scripts/calc-aurora.mjs`; магнитную широту НЕ публикуем: простая модель врёт на 3–5°). Фото (24.10): 21 фото с Wikimedia Commons, свободные лицензии, подпись и автор под каждым, список `/photo-credits/`. Как добавить фото: тема в `data/photo-queries.json` → push → workflow «Find photos» кладёт варианты и листы-превью на ветку `photos` → выбрать, вписать в `data/photos.json` (alt, подпись) → `PHOTOS_DIR=<папка с веткой photos> node scripts/place-photos.mjs`. Звёзды `/stargazing/` и 5 мест (`scripts/calc-stargazing.mjs`: тёмные безлунные недели, сезон Млечного Пути). Страницы под туры: `/aurora/tours/`, `/eclipse-2027/trip-planning/`, блоки «Booking…» на страницах мест. Партнёрки (24.10): `data/partners.json`; Viator одобрен 5.11 и ВКЛЮЧЁН (15 ссылок на страницы направлений, формат `?pid=P00329707&mcid=42383&medium=link&campaign=<id>`), остальные `enabled: false`; после одобрения: `enabled: true` и `url` у нужных ссылок → появится помеченная кнопка через `/go/<id>/` (в URL нет бренда, `/go/` закрыт от поиска). Pinterest: картинки `/pins/`, рисует `/pin/<id>/`, снимки `npm run build && npm run pins && npm run build` (локально, нужен Playwright); код подтверждения Pinterest вписать в `src/lib/site.ts` → `pinterestVerify`. SEO (24.10): у каждой страницы своя картинка для соцсетей (`photo` в Layout, `public/photos/<id>-og.jpg`), «хлебные крошки» и разметка schema.org; коды Google/Bing/Pinterest вписываются в `src/lib/site.ts`. Остальные: главная, `/eclipse-2027/`, `/eclipse-2027/where-to-watch/` (30 мест), `/meteor-showers/` (вердикты Go/Maybe/Skip), `/how-we-make-our-numbers/`, About, Editorial policy, Contact, Disclosure, Privacy, Terms, 404.
- Цифры затмения считает `npm run calc` (Astronomy Engine, поправка 3.1 с по точке EclipseWise, три проверочные точки). Луна по потокам сверена с IMO. Результат в `data/*.json`, коммитится.
- `npm run build`, потом `npm run check` (alt, ссылки, якоря, title/description/h1).
- Деплой: `.github/workflows/deploy.yml`, при push в main и раз в день 04:30 Богота (чтобы счётчик дней и список «ближайшее» обновлялись), Node 24: Astro 7 не идёт на Node 22.23.3. FTP-доступ открывается прямо в папке домена, поэтому файлы кладутся в корень (`./`), не в `public_html/`. Секреты FTP есть, сайт выложен 24.10. GitHub сам выключает расписание в публичном репозитории после 60 дней без коммитов: при долгой паузе сделать любой коммит (после правки 18.12 запас примерно до 16.02.2027).

## Подписка на почту (24.10)
- Форма `src/components/SignupForm.astro` (главная, затмение, метеоры, сияние, звёзды, все затмения) → `public/api/subscribe.php` на хостинге → файл `subscribers.csv` в ПРИВАТНОМ репозитории `alexbogota/worthgoingout-subscribers` (ключ: секрет `SUBSCRIBE_TOKEN`, при деплое пишется в `private/config.php`, папка `private/` закрыта .htaccess). Без ключа адреса копятся на хостинге в `private/pending.csv` и уйдут в GitHub при первой подписке после появления ключа. После каждого деплоя проверка пишет в Summary «Sign-up check» и что папка `private/` закрыта (если открыта, деплой красный). Адреса НИКОГДА не класть в публичный репозиторий.
- 14.12: ключ так и не задан (Sign-up check после деплоя: `configured:false`), приватного репозитория ещё нет, так что адреса, если были, ждут в `private/pending.csv`. Сделать (п. 9): создать приватный репозиторий `alexbogota/worthgoingout-subscribers`, fine-grained токен только на него с правом Contents: Read and write, вписать токен в секрет `SUBSCRIBE_TOKEN` репозитория сайта, дождаться деплоя: в Summary должно стать `configured:true`, `repoReachable:true`.

## Что ждёт владельца
1. В File Manager удалить лишнюю папку `public_html` внутри папки домена (копия сайта от первого деплоя) и проверить, что за папка `github` там же.
2. Почта contact@worthgoingout.com (она на страницах): похоже, уже есть; проверить, что письма доходят.
3. ~~Подпись автора на About~~: решено 2.11, бренд «Worth Going Out», без имён и без «команды»; про ИИ написано на `/editorial-policy/`.
4. Юридические страницы (Privacy, Terms) шаблонные, юристом не проверены.
5. Заявки: Viator одобрен 5.11; осталось GetYourGuide (через Travelpayouts) и Awin (Unistellar, DwarfLab).
6. Search Console подтверждён 2.11 (код в `googleVerify`). Ждём от владельца: sitemap в Search Console.
7. Статистика: GoatCounter подключён 2.11 (`site.goatcounter` в `src/lib/site.ts`, скрипт в `Layout.astro`, кабинет worthgoingout.goatcounter.com). В Privacy раздел «Analytics» назван сервис. Страницы `/pin/` без счётчика.
8. Bing Webmaster Tools: сайт добавлен 18.12. Проверить, что в Bing в разделе Sitemaps есть `https://worthgoingout.com/sitemap-index.xml`. IndexNow уже шлёт изменённые страницы в Bing после каждого деплоя.
9. Ключ для подписки: см. «Подписка на почту», строка от 14.12.

## Страницы под поиск (24.10)
- Затмение 2027 по городам: `/eclipse-2027/<город>/` (215 мест: 30 из `data/eclipse-places.json` + 185 из `data/eclipse-cities.json`, считает `scripts/calc-eclipse.mjs`), список `/eclipse-2027/cities/`. Новый город = строка в `data/eclipse-cities.json` → `npm run calc`. Сверка с National Eclipse на странице методологии.
- Сияние по месяцам `/aurora/<место>/<месяц>/` (84) и звёзды по месяцам `/stargazing/<место>/<месяц>/` (60); общие функции `scripts/lib-sun.mjs`.
- IndexNow: после каждого деплоя изменённые страницы уходят в Bing/Яндекс (ключ `public/<ключ>.txt`, скрипт `scripts/indexnow.mjs`). 18.12 исправлено: случайный id в форме подписки менял 365 страниц при каждой сборке, и они каждый день уходили в Bing пачкой (предупреждение «IndexNow Batch Mode»). Не вставлять в страницы случайные значения и время сборки.

## Срок годности данных
- Метеорные потоки в `data/showers.json` до Персеид (12 авг 2027): до мая 2027 добавить следующий год из календаря IMO и `npm run calc` (проверка `npm run check` предупредит за 90 дней). Фазы Луны до февраля 2028; месяцы сияния и звёзд до декабря 2027 (проверка предупредит); затмения до 2030.

## Правила
- Цифры только из расчёта или из источника на странице; «самое длинное затмение века» НЕ писать (это неверно: 2009 год дольше).
- Правило вердиктов публичное (`src/lib/sky.ts` RULE и страница методологии должны совпадать).
- Ничего не публиковать в соцсети без «ок» владельца на точный текст.
- Партнёрские ссылки только через свои `/go/<имя>/`, помечены. Владельцу писать по-русски, просто.

## Дальше (этапы)
2: раздел Aurora (живой Kp с NOAA, CORS не проверен), страницы городов затмения, техника/телескопы. 3: партнёрские блоки, Sky this month. Подробнее в проекте «astro» на claude.ai (worthgoingout-site-concept, -blueprint, -decisions).

## Сделано после запуска
- Viator включён 5.11: ссылки на страницы направлений (не на отдельные туры). Abisko ведёт на страницу парка Abisko, NamibRand на Sossusvlei, Aoraki/Mackenzie на Lake Tekapo, Teide на ночные туры Тенерифе.
- Подборки туров (5.11): `data/tour-picks.json` (описания) + ссылки `tours-<место>-<имя>` в `data/partners.json`, компонент `TourPicks.astro` на `/aurora/<место>/`. Сейчас только Тромсё (8 вариантов про сияние). Без цен и рейтингов, дата чтения в файле. Чтобы добавить место: блок в `tour-picks.json` + ссылки в `partners.json` (формат как у других).
- Фото мест (6.11): у каждого из 7 мест сияния по 2–3 фото города и природы (Wikimedia Commons), список в `data/aurora-places.json` → `gallery`, компонент `PlaceGallery.astro` (широкая панорама занимает ряд целиком, `focus` в photos.json сдвигает кадрирование). Фото туров с Viator НЕ копируем (чужие права, правила программы). Для звёзд и стран затмения такого блока ещё нет.
- Всё то же для звёзд и стран затмения (6.11): галереи фото (`gallery` в `data/stargazing-places.json` и `data/eclipse-countries.json`) и подборки туров (`data/tour-picks.json`: ключи = слаг места; `titles`, `intros`; ссылки `tours-/stars-/trips-<место>-<имя>` в `data/partners.json`). Всего 101 подборка Viator, без цен и рейтингов. Страницы по месяцам (`/aurora/<место>/<месяц>/`) пока без галерей и подборок.
- Соцсети (12.11): Mastodon `@worthgoingout@mastodon.social` (ссылка rel=me в `Layout.astro`), Bluesky с хэндлом `worthgoingout.com` (файл `public/.well-known/atproto-did`), Pinterest (домен подтверждён, код в `pinterestVerify`).
