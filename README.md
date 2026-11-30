✅ Обновлённый чек-лист: Обучение + Создание магазина (соло, Inertia + Vue)

---

🏗️ СПРИНТ 0 — Фундамент и процесс

Инструменты установлены

□ Docker Desktop
□ Git
□ GitHub CLI (gh) — gh --version
□ Node.js 20 LTS
□ VS Code + расширения (Intelephense, Vue Official, Tailwind, ESLint, Prettier, GitLens)
□ Аккаунт GitHub (с 2FA)
□ Аккаунт Figma
□ Аккаунт Notion

Окружение запущено

□ docker-compose.yml (app, nginx, mysql, redis, mailpit, meilisearch, vite)
□ docker/php/Dockerfile
□ docker/nginx/default.conf
□ docker compose up -d — все контейнеры healthy
□ Laravel 11 в src/
□ .env настроен (DB, Redis, Mail, Scout)
□ php artisan migrate — успешно

Inertia + Vue + Tailwind

□ inertiajs/inertia-laravel установлен
□ HandleInertiaRequests middleware подключён
□ Vue 3 + @inertiajs/vue3 установлены
□ Tailwind установлен и настроен
□ vite.config.js с Vue-плагином
□ app.js с createInertiaApp
□ app.blade.php с @inertia и @vite
□ Pages/Home.vue отображается на localhost:8080

Git + GitHub (базовый setup)

□ git init, ветка main
□ .gitignore (vendor, node_modules, .env, build)
□ .editorconfig
□ .gitattributes (LF, бинарники)
□ Репозиторий на GitHub
□ main защищён (см. «Branch protection» ниже)
□ Первый коммит запушен
□ SSH-ключ добавлен на GitHub (ssh -T git@github.com)
□ gh auth login выполнен
□ CODEOWNERS файл (.github/CODEOWNERS) — для соло = ты на всё
□ README.md с описанием, стеком, быстрым стартом
□ LICENSE (если планируешь открывать код)
□ PR-шаблон (.github/PULL_REQUEST_TEMPLATE.md)
□ Шаблоны issue (.github/ISSUE_TEMPLATE/bug_report.md и feature_request.md)
□ Labels созданы (bug, feature, chore, docs, refactor, blocked)
□ Milestones (Спринт 0, Спринт 1…)
□ Dependabot включён (.github/dependabot.yml)
□ Secret scanning включён (Settings → Code security)
□ gh алиасы для частых команд

CI

□ .github/workflows/ci.yml
□ CI проходит ✅ (тесты + build)

Документация

□ docs/brief.md
□ docs/architecture.md
□ docs/roadmap.md
□ docs/git-workflow.md — описание твоего git-flow
□ README.md в корне
□ GitHub Projects с колонками (Backlog / Todo / In progress / Review / Done)
□ Задачи Спринта 0 и 1 созданы

---

🔧 ФАЗА GIT-1 — Git под капотом

Основы внутренностей

□ Три состояния: working tree / staging / repository
□ .git/ — что внутри: HEAD, refs/, objects/, index, config
□ Объекты Git: blob, tree, commit, tag
□ Как формируется SHA-1 хэш коммита
□ Ветка = указатель на коммит (не копия)
□ HEAD — attached vs detached
□ Разница git reset --soft / --mixed / --hard
□ Разница reset / revert / restore
□ git diff (working tree) vs git diff --staged vs git diff HEAD
□ git log --oneline --graph --all — читаю граф

Ежедневные команды (отработаны до автоматизма)

□ git status, git add -p (по кускам)
□ git commit -m, git commit --amend
□ git log, git show, git blame
□ git switch / git checkout
□ git branch -a, git branch -d, git branch -D
□ git fetch vs git pull
□ git pull --rebase
□ git push -u origin <branch>
□ git push --force-with-lease (никогда --force)
□ git remote -v, git remote add, git remote set-url

Продвинутые операции

□ git stash (save, pop, apply, list, drop)
□ git cherry-pick <hash>
□ git rebase <branch>
□ Interactive rebase: git rebase -i HEAD~N (squash, reword, edit, drop, fixup)
□ git reflog — спасение «потерянных» коммитов
□ git bisect — поиск коммита с багом
□ git clean -fd (осторожно)
□ git gc, git prune — обслуживание
□ git worktree — параллельные ветки в разных папках
□ git tag — annotated vs lightweight
□ git submodule — понимаю, но не использую без нужды

Merge-конфликты

□ Понимаю 3-way merge
□ Маркеры <<<<<<<, =======, >>>>>>>
□ Разрешаю в VS Code
□ git merge --abort, git rebase --abort
□ git mergetool
□ git rerere (запоминание разрешений)
□ Разрешение конфликта в GitHub Web UI

Хуки

□ .git/hooks/pre-commit — запуск линтера
□ commit-msg — проверка Conventional Commits
□ pre-push — запуск тестов
□ husky (если перейдёшь на JS-экосистему) или captainhook (PHP)
□ php artisan-задачи в pre-commit (например, pint, phpstan)

---

🌿 ФАЗА GIT-2 — Ветвление (профессиональная модель)

Стратегия ветвления

□ Знаю Git Flow: main / develop / feature/* / release/* / hotfix/*
□ Знаю GitHub Flow: feature/* → PR → main
□ Знаю trunk-based: короткоживущие ветки, feature flags
□ Выбрал модель для проекта → зафиксировал в docs/git-workflow.md
□ Правило именования: feature/xxx, fix/xxx, chore/xxx, docs/xxx

Коммиты

□ Conventional Commits: feat:, fix:, chore:, docs:, refactor:, test:, perf:
□ Формат: <type>(<scope>): <description>
□ Коммит = одна логическая единица
□ Тело коммита: почему, а не что
□ Breaking changes: feat!: ... или BREAKING CHANGE:

Merge strategy

□ Merge commit (--no-ff) — сохраняет историю
□ Squash and merge — один коммит на PR (мой дефолт для фич)
□ Rebase and merge — линейная история, все коммиты
□ Когда что использовать — понимаю
□ Merge queue (для команды) — знаю, что это

Версионирование

□ Semver (major.minor.patch)
□ CHANGELOG.md в формате Keep a Changelog
□ git tag v1.0.0 + push тега
□ Релизы на GitHub

---

🐙 ФАЗА GIT-3 — GitHub как профессионал

Структура репозитория (понимаю каждую вкладку)

□ Code — файлы, README, About (description, topics, website, license)
□ Issues — задачи, баги, обсуждения
□ Pull requests — ревью, обсуждения
□ Actions — CI/CD
□ Projects — kanban-доска
□ Wiki — документация (необязательно, лучше docs/ в репо)
□ Discussions — Q&A, идеи (для open source)
□ Insights — graph, contributors, traffic, code frequency
□ Settings — branches, secrets, webhooks, security

Issues — рабочий инструмент

□ Создание issue
□ Labels — обязательны (bug, enhancement, …)
□ Milestones — привязаны к спринту
□ Assignees, reviewers
□ Issue templates (.github/ISSUE_TEMPLATE/*.md) — автоматически при создании
□ Task lists в issue (- [ ])
□ Auto-close: Closes #123, Fixes #456 в PR
□ Link PR ↔ Issue через правую панель
□ Pin важных issue
□ Transfer между репо
□ Convert issue → discussion
□ Sub-issues (иерархия)
□ Saved replies (для частых ответов)

Pull Requests — как в студии

□ Draft PR — пока не готово
□ PR template автоматически
□ Описание: что, почему, как тестить, screenshots
□ Linked issue в описании
□ Files changed — построчный ревью
□ Single comment / multi-line comment / suggest change
□ Resolve conversation
□ Re-request review
□ Кнопки ревью: Approve / Request changes / Comment
□ Status checks — обязательны перед merge
□ Выбор merge strategy (squash / merge / rebase)
□ Auto-merge после зелёного CI
□ Удаление ветки после merge
□ Конфликты: Resolve via web vs локально
□ Compare вкладки (commits / files changed / checks)

Projects (kanban)

□ Создан Project для магазина
□ Views: Board / Table / Roadmap
□ Custom fields: Status, Priority, Sprint, Size
□ Автоматизации: PR linked → status = Review; PR merged → Done
□ Фильтры: assignee:@me is:open label:bug
□ Group by, sort
□ Iterations (спринты)

GitHub Actions (глубоко)

□ .github/workflows/*.yml — структура
□ Triggers: push, pull_request, workflow_dispatch (ручной), schedule
□ jobs, steps, runs-on, needs
□ Marketplace: checkout, setup-php, setup-node, cache
□ Matrix strategy (тесты на PHP 8.2 + 8.3)
□ Secrets: Settings → Secrets → репо / environment
□ Использование: ${{ secrets.MY_KEY }}
□ Environments: staging / production + required reviewers
□ Conditional steps: if: github.ref == 'refs/heads/main'
□ Artifacts: upload/download
□ Cache: actions/cache для vendor/, node_modules/
□ Reusable workflows (workflow_call)
□ Composite actions
□ gh run list, gh run view, gh run watch

Releases & Tags

□ git tag -a v1.0.0 -m "Release v1.0.0"
□ git push origin v1.0.0
□ GitHub Release через UI / gh release create
□ Auto-generated release notes
□ Attach binaries/artifacts
□ CHANGELOG.md обновлён перед релизом

Коллаборация

□ Fork → PR (понимаю модель, даже если соло)
□ @username в комментариях
□ Cross-references: #123, owner/repo#123, path/to/file
□ Discussions (если open source)
□ Star / Watch / Fork — знаю разницу
□ Issue → branch прямо из UI (Create a branch)

Безопасность

□ 2FA на аккаунте (обязательно)
□ SSH-ключ (не HTTPS с паролем)
□ Signed commits (GPG или SSH — git commit -S)
□ Branch protection для main:
  □ Require PR before merging
  □ Require approvals (≥1)
  □ Require status checks (CI)
  □ Require linear history
  □ Require conversation resolution
  □ Do not allow force push
  □ Do not allow deletion
  □ Include administrators (для соло — тоже защищает от себя)
□ Rulesets (новый механизм, замена branch protection)
□ CODEOWNERS — кто за что отвечает
□ Dependabot alerts + version updates (.github/dependabot.yml)
□ Secret scanning + push protection
□ Code scanning (CodeQL) — если есть публичный код
□ Environment secrets для прода
□ Webhooks — понимаю, что это, для интеграций

GitHub CLI (gh) — не открываю браузер для рутины

□ gh auth login, gh auth status
□ gh repo clone, gh repo create
□ gh pr create, gh pr list, gh pr view, gh pr checkout, gh pr merge, gh pr diff
□ gh pr review --approve / --request-changes / --comment
□ gh issue create, gh issue list, gh issue view, gh issue close
□ gh run list, gh run view, gh run watch
□ gh release create
□ gh api — для всего остального
□ gh alias set — свои сокращения

---

🆘 ФАЗА GIT-4 — Решение проблем (понимаю, как чинить)

Я вляпался — как выйти

□ Случайно закоммитил в main → git reset HEAD~1 + новый feature/* + push --force-with-lease
□ Случайно git reset --hard → git reflog → git reset --hard <hash>
□ Удалил ветку → git reflog → git checkout -b branch <hash>
□ Не туда закоммитил → git log → git cherry-pick <hash> в правильную ветку → git reset --hard HEAD~1
□ Хочу отменить последний коммит → git reset --soft HEAD~1
□ Хочу изменить сообщение последнего → git commit --amend
□ Хочу объединить 3 коммита → git rebase -i HEAD~3 (squash)
□ Хочу вытащить файл из старого коммита → git checkout <hash> -- path/to/file
□ Опечатка в 5-коммитной истории → git rebase -i → edit → fix → commit --amend → rebase --continue
□ Закоммитил .env → убрать из истории через git-filter-repo / BFG → ротировать все ключи → добавить в .gitignore (⚠️ хэш-ротация обязательна!)
□ Закоммитил пароль → то же самое + сменить пароль немедленно
□ Случайно закоммитил node_modules → git rm -r --cached node_modules → в .gitignore → коммит
□ Merge-конфликт при pull → разрешить маркеры → git add → git commit
□ PR висит с конфликтом с main → git fetch → git rebase origin/main → force-with-lease
□ Случайно git push --force и снёс чужие коммиты → git reflog на сервере не работает → чинить через git reflog локально + re-push
□ detached HEAD → git switch -c new-branch (сохранить) или git switch - (уйти)
□ «Fatal: refusing to merge unrelated histories» → git pull --allow-unrelated-histories

Проблемы CI/Actions

□ CI красный → смотрю logs (gh run view --log)
□ Секреты не подхватились → проверить Settings → Secrets → имя (регистрозависимо)
□ Кэш сломался → инвалидировать key в actions/cache
□ Тесты локально зелёные, в CI — нет → версия PHP / БД / окружения
□ PR заблокирован required checks → проверить, что check включён в branch protection
□ workflow не запускается → проверить trigger (on:) и ветку

Проблемы PR/ревью

□ Хочу обновить PR после ревью → новый коммит в ту же ветку (не amend, если уже ревьюили — иначе теряются комменты)
□ Хочу откатить merge в main → git revert -m 1 <merge_hash> (знаю про -m 1)
□ Случайно закрыл PR → Reopen
□ Случайно удалил ветку после merge → git push origin <hash>:refs/heads/<branch> из reflog
□ Хочу cherry-pick из чужого PR → gh pr checkout <n> → git cherry-pick <hash>

---

🔄 ЕЖЕДНЕВНЫЙ GIT/GITHUB WORKFLOW (отработан)

Утро

□ git checkout main && git pull --rebase
□ git checkout -b feature/xxx
□ Создал Draft PR сразу (gh pr create --draft) — чтобы связать с issue
□ Проверил в GitHub Projects, что задача → In progress

В течение дня

□ Коммиты через git add -p (осмысленные куски)
□ Conventional Commits в сообщениях
□ git push каждый день (не держать только локально)
□ Если main ушёл вперёд — git rebase origin/main

Вечером

□ Всё закоммичено, запушено
□ CI зелёный (gh pr checks)
□ Draft → Ready for review
□ Self-review через 30 минут (свежим взглядом)
□ Squash and merge через gh pr merge --squash
□ Ветка удалена (--delete-branch)
□ Задача → Done в Projects
□ git checkout main && git pull

Еженедельно

□ Проверить Dependabot PR, обновить зависимости
□ Проверить открытые issues, приоритизировать
□ Обновить CHANGELOG.md, если был релиз
□ Проверить Insights → traffic (для открытых репо)

Релиз

□ CHANGELOG.md обновлён
□ Версия в composer.json / package.json (если нужно)
□ git tag -a vX.Y.Z -m "..."
□ git push origin vX.Y.Z
□ gh release create vX.Y.Z --generate-notes
□ Деплой в прод
□ Проверить прод

---

🧱 ФАЗА 0 — PHP-фундамент

□ Типы (declare(strict_types=1), union, nullable)
□ readonly свойства
□ Enum (backed)
□ Attributes
□ Traits
□ Interfaces
□ Абстрактные классы
□ __construct, __get, __call
□ Composer: composer.json, autoload PSR-4
□ PSR-1/2/4/7/11/12
□ HTTP: методы, статусы, headers, cookies, sessions
□ Мини-роутер на чистом PHP написан

---

⚙️ ФАЗА 1 — Laravel под капотом

□ public/index.php, bootstrap/app.php, Application::handleRequest()
□ Service Container: bind, singleton, scoped, instance
□ Reflection-резолвинг
□ Service Providers: register() vs boot()
□ bootstrap/providers.php
□ Facades: __callStatic, getFacadeAccessor()
□ Ключевые фасады (Route, DB, Cache, Auth, Queue, Storage, Event, Log)
□ HTTP Kernel: bootstrap-цепочка
□ Middleware Pipeline («луковица»)
□ Config: .env → config(), config:cache
□ Ловушка env() после config:cache
□ php artisan about
□ Диаграмма запроса (/docs/request-lifecycle.md)
□ Свой ShopServiceProvider

---

🔩 ФАЗА 2 — Компоненты Laravel

Роутинг

□ routes/web.php, routes/api.php
□ Route groups, prefix, name
□ Route Model Binding ({product:slug})
□ SubstituteBindings
□ php artisan route:list

Middleware

□ handle($request, $next)
□ Регистрация в bootstrap/app.php
□ Alias, append, prepend
□ Свой middleware

Контроллеры + DI

□ Resource-контроллеры
□ Резолвинг через контейнер
□ FormRequest авторезолв

Eloquent

□ Model → Builder → Query\Builder → PDO
□ $fillable, $guarded, fill()
□ save(), create(), update()
□ Связи: hasMany, belongsTo, belongsToMany, hasOne
□ with() — N+1
□ $casts, $appends
□ Scopes (local, global)
□ Observers + модельные события

Миграции / Сидеры / Фабрики

□ php artisan make:model -mfs
□ Типы полей, foreignId()->constrained()
□ Индексы
□ Фабрики с has(), for()
□ migrate:fresh --seed

Схема БД магазина

□ categories, products, product_variants, product_images
□ carts, cart_items
□ orders, order_items, order_status_history
□ payments, addresses
□ promo_codes, reviews

Blade (минимум)

□ app.blade.php, @vite, @inertia

Валидация

□ Validator базово
□ FormRequest
□ CheckoutRequest, ProductRequest, ReviewRequest

Конфиг

□ config/shop.php

---

🛒 ФАЗА 3 — E-commerce

Аутентификация

□ Breeze/Fortify
□ Регистрация / логин / logout
□ Сброс пароля (Mailpit)
□ Гостевая корзина (session_id)
□ Merge при логине

Авторизация

□ Gates
□ Policies (OrderPolicy, ProductPolicy)
□ @can, can: middleware

События

□ Event + Listener
□ Автодискавери
□ OrderPlaced, PaymentSucceeded, ProductOutOfStock

Очереди

□ Redis driver
□ Horizon
□ ShouldQueue
□ Failed jobs

Кэш

□ Cache::remember
□ Cache tags
□ Инвалидация

Storage

□ Диски (local, public, s3)
□ Загрузка картинок товара
□ intervention/image

Платежи

□ Шлюз выбран
□ SDK
□ Создание платежа
□ Webhook /webhooks/payment (без CSRF)
□ Проверка подписи
□ Статусы

Поиск

□ Scout + Meilisearch
□ Searchable на Product
□ scout:import

Админка (Filament v3)

□ Panel + login
□ CategoryResource, ProductResource
□ OrderResource + смена статуса
□ PromoCodeResource, UserResource
□ Policies
□ Дашборд с виджетами

Email

□ Mailpit / Postmark
□ Mailable: OrderConfirmation, PasswordReset
□ Markdown-шаблоны
□ Через очередь

API

□ Sanctum (токены / SPA-сессии)

SEO

□ Мета-теги
□ sitemap.xml, robots.txt
□ Open Graph
□ Schema.org
□ ЧПУ

---

🏛️ ФАЗА 4 — Архитектура

□ Actions pattern (PlaceOrderAction, AddToCartAction)
□ Services (CartService, PricingService)
□ DTOs (AddressData, CheckoutData)
□ Репозитории — только если обосновано
□ Контроллеры ≤ 10 строк
□ Feature-тесты (Pest)
□ Unit-тесты
□ Http::fake(), Queue::fake(), Event::fake()
□ RefreshDatabase
□ Coverage ≥ 60% на критичных модулях

---

🚀 ФАЗА 5 — Production

□ php artisan optimize
□ config:cache, route:cache, view:cache, event:cache
□ OPcache + validate_timestamps=0
□ PHP-FPM tuned
□ Horizon в проде
□ Sentry
□ Uptime Kuma
□ HTTPS + Let's Encrypt / Cloudflare
□ TrustProxies
□ Rate limiting
□ Бэкап БД + restore проверен
□ Deployer / GitHub Actions деплой
□ Staging отдельно от прода
□ GitHub Environment production + required reviewer
□ Логи: storage/logs + Sentry

---

📊 КОНТРОЛЬНЫЕ ТОЧКИ (Go/No-Go)

Конец Спринта 0

□ Проект запускается одной командой
□ Inertia-страница отображается
□ CI зелёный
□ Документация есть
□ PR-шаблон, issue-шаблоны, CODEOWNERS на месте
□ gh pr create работает без браузера
□ Branch protection активен на main
□ .github/workflows/ci.yml проходит на первом PR

Конец Спринта 1 (Модели + Каталог)

□ Схема БД готова
□ Сидер: 5 категорий + 50 товаров
□ Каталог работает
□ Filament CRUD
□ Никакой DB:: в контроллерах
□ Первый squash-merge PR через gh pr merge
□ First GitHub Release v0.1.0

Конец Спринта 2 (Корзина)

□ Корзина работает
□ Гостевая корзина в сессии
□ Feature-тест
□ Умею решать merge-конфликт
□ Умею rebase ветку на свежий main

Конец Спринта 3 (Checkout + Оплата)

□ Форма оформления
□ Заказ в БД
□ Платёж в тестовом режиме
□ Webhook
□ Письмо в Mailpit
□ v0.2.0 релиз с CHANGELOG

Конец Спринта 4 (ЛК + фичи)

□ ЛК, избранное, отзывы, промокоды
□ Поиск Meilisearch

Конец Спринта 5 (Архитектура)

□ Actions вынесены
□ 20+ feature-тестов
□ Контроллеры тонкие
□ Coverage ≥ 60%
□ Умею git bisect находить баг

Конец Спринта 6 (Production)

□ Прод задеплоен
□ Домен + HTTPS
□ Sentry, Horizon, бэкапы
□ Staging отдельно
□ Lighthouse ≥ 90
□ v1.0.0 — production release на GitHub
□ Environment production с required reviewer

---

📋 ЕЖЕДНЕВНЫЙ РИТУАЛ

□ Утро: GitHub Projects → что сегодня
□ git pull --rebase → git checkout -b feature/xxx
□ Draft PR сразу через gh pr create --draft
□ Работа над одной задачей
□ Коммит в обед (Conventional Commits)
□ Конец дня: git push → Ready for review → self-review → gh pr merge --squash --delete-branch
□ Задача → Done
□ Если сломалось — записать в docs/bugs.md
□ Раз в неделю: проверить Dependabot, issues, insights

---

🎯 ИТОГО

Блок Готово?
Спринт 0 — Фундамент ⬜
GIT-1 — Под капотом ⬜
GIT-2 — Ветвление ⬜
GIT-3 — GitHub профи ⬜
GIT-4 — Решение проблем ⬜
Фаза 0 — PHP ⬜
Фаза 1 — Laravel под капотом ⬜
Фаза 2 — Компоненты ⬜
Фаза 3 — E-commerce ⬜
Фаза 4 — Архитектура ⬜
Фаза 5 — Production ⬜
Магазин работает в проде ⬜

---

Правило: каждый PR в проекте = тренировка одного из пунктов GIT-разделов. Не изучай Git отдельно от проекта — Git учится руками через ежедневные PR магазина. Если по какому-то пункту затык — возвращайся, разберём конкретный сценарий.