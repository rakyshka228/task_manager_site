<details>
<summary> English </summary>

# Task Tracking

**Task Tracking** is a Django web application for creating and managing a task list. Users can add tasks, view detailed information, edit task properties, delete entries, and track progress.

## Main Features

**Task Management**
* Create new tasks.
* View the list of all tasks.
* View detailed information about an individual task.
* Edit existing tasks.
* Delete tasks after confirmation.
* Add a description and a due date.

**Task Statuses**
* `todo` — the task is waiting to be completed.
* `in_progress` — the task is in progress.
* `done` — the task is completed.

**Task Priorities**
* `low` — low priority.
* `medium` — medium priority.
* `hight` — high priority.

**Filtering**
* Filter tasks by status and priority.
* Search for tasks by assigned user.
* Combine multiple filters.

**User Accounts**
* Register new users.
* Sign in and sign out.
* Use Django's built-in authentication system.
* Automatically sign in the user after registration.

**Task Assignment**
* Assign a task to a specific user.
* View the user assigned to a task.
* Display edit and delete buttons for the user assigned to the task.

## Demo

<details>
<summary> Home page </summary>
<img width="427" height="272" alt="image" src="https://github.com/user-attachments/assets/6bfce856-e942-4099-9a29-bf910cd30486" />
</details>
<details>
<summary> Creating a task </summary>
<img width="485" height="719" alt="Screenshot 2026-12-11 134030" src="https://github.com/user-attachments/assets/22be09e1-448c-4969-bea1-56f7727eceb7" />
</details>
<details>
<summary> Completed task </summary>
<img width="246" height="160" alt="image" src="https://github.com/user-attachments/assets/5accf4eb-c384-4440-8940-3dbec92c59dc" />
</details>
<details>
<summary> Sign in/Registration </summary>
<img width="559" height="200" alt="image" src="https://github.com/user-attachments/assets/93762ed0-1a0e-45ca-a26d-a6f742055db4" />
<img width="484" height="237" alt="image" src="https://github.com/user-attachments/assets/24df4a02-2fe9-4ea8-888d-2b7cfa1608d5" />
</details>

## Project Structure

* `manage.py` — runs Django management commands.
* `db.sqlite3` — SQLite database.
* `task_tracking/` — project settings and main URL configuration.
* `tasks/` — the application's main logic.
* `tasks/models.py` — task data model.
* `tasks/forms.py` — task creation and filtering forms.
* `tasks/views.py` — request handlers and application logic.
* `tasks/urls.py` — application routes.
* `tasks/admin.py` — registers the model in the administration panel.
* `tasks/migrations/` — database schema migrations.
* `templates/` — HTML page templates.
* `.gitignore` — files excluded from Git.

## Main Files

**`task_tracking/settings.py`** — contains Django settings, installed applications, middleware, template configuration, SQLite settings, authentication and post-login redirects. Development mode `DEBUG` is enabled.

**`task_tracking/urls.py`** — connects the Django administration panel and the routes of the `tasks` application.

**`tasks/models.py`** — defines the `Task` model, including the task title, description, status, priority, due date, and the `owner` foreign key linking the task to a user.

**`tasks/forms.py`** — contains `TaskFilterForm` for filtering and `TaskCreateForm` for creating and editing tasks. It defines available status and priority values and configures form fields.

**`tasks/views.py`** — handles user requests, displays task lists and details, creates, edits and deletes tasks, implements registration and authentication, and filters tasks.

**`tasks/urls.py`** — maps URL addresses to application handlers and defines task, registration, sign-in and sign-out routes.

**`tasks/admin.py`** — registers the `Task` model in the Django administration panel.

**`tasks/tests.py`** — file intended for automated application tests.

## Templates and Interface

* `templates/base.html` — main HTML template with navigation and the shared page structure.
* `templates/tasks/task_list.html` — task list and filtering form.
* `templates/tasks/task_detail.html` — details of the selected task.
* `templates/tasks/task_create.html` — task creation form.
* `templates/tasks/task_update.html` — task editing form.
* `templates/tasks/task_delete.html` — task deletion confirmation.
* `templates/auth/login.html` — sign-in page.
* `templates/auth/register.html` — registration page.

The interface uses CSS embedded in `base.html` and Bootstrap components.

## Technologies

* **Backend:** Python and Django.
* **Frontend:** HTML and CSS.
* **CSS Framework:** Bootstrap 5.3.8 via CDN.
* **Database:** SQLite.
* **Templates:** Django Template Language.
* **Authentication:** `django.contrib.auth` and Django sessions.
* **Forms:** Django Forms and ModelForm.
* **Version Control:** Git.

## Running the Project

1. Install Python.
2. Navigate to the project directory.
3. Create a virtual environment:

```bash
python -m venv venv
```

4. Activate it:

```bash
venv\\Scripts\\activate
```

5. Install Django:

```bash
pip install django
```

6. Apply database migrations:

```bash
python manage.py migrate
```

7. Start the local server:

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

</details>


<details>
<summary> Ukrainian/Українська </summary>

# Task Tracking

**Task Tracking** — вебзастосунок на Django для створення та керування списком завдань. Користувач може додавати завдання, переглядати детальну інформацію, змінювати їхні параметри, видаляти записи та відстежувати виконання.

## Основні можливості

**Керування завданнями**
* Створення нових завдань.
* Перегляд списку всіх завдань.
* Перегляд детальної інформації про окреме завдання.
* Редагування наявних завдань.
* Видалення завдань із підтвердженням дії.
* Додавання опису та терміну виконання.

**Статуси завдань**
* `todo` — завдання очікує на виконання.
* `in_progress` — завдання перебуває в процесі виконання.
* `done` — завдання виконано.

**Пріоритети завдань**
* `low` — низький пріоритет.
* `medium` — середній пріоритет.
* `hight` — високий пріоритет.

**Фільтрація**
* Фільтрація завдань за статусом і пріоритетом.
* Пошук завдань за призначеним користувачем.
* Можливість поєднувати кілька фільтрів.

**Облікові записи**
* Реєстрація нових користувачів.
* Вхід до облікового запису та вихід із нього.
* Використання вбудованої системи автентифікації Django.
* Автоматичний вхід користувача після реєстрації.

**Призначення виконавців**
* Можливість призначити завдання певному користувачеві.
* Можливість переглядати виконавця завдання.
* Відображення кнопок редагування та видалення для користувача, призначеного виконавцем завдання.

## Демонстрація

<details>
<summary> Головна сторінка </summary>
<img width="427" height="272" alt="image" src="https://github.com/user-attachments/assets/6bfce856-e942-4099-9a29-bf910cd30486" />
</details>
<details>
<summary> Створення завдання </summary>
<img width="485" height="719" alt="Знімок екрана 2026-12-11 134030" src="https://github.com/user-attachments/assets/22be09e1-448c-4969-bea1-56f7727eceb7" />
</details>
<details>
<summary> Виконане завдання </summary>
<img width="246" height="160" alt="image" src="https://github.com/user-attachments/assets/5accf4eb-c384-4440-8940-3dbec92c59dc" />
</details>
<details>
<summary> Вхід/Реєстрація </summary>
<img width="559" height="200" alt="image" src="https://github.com/user-attachments/assets/93762ed0-1a0e-45ca-a26d-a6f742055db4" />
<img width="484" height="237" alt="image" src="https://github.com/user-attachments/assets/24df4a02-2fe9-4ea8-888d-2b7cfa1608d5" />
</details>

## Структура проєкту

* `manage.py` — запуск команд керування Django.
* `db.sqlite3` — база даних SQLite.
* `task_tracking/` — налаштування проєкту та основні URL-адреси.
* `tasks/` — основна логіка застосунку.
* `tasks/models.py` — модель зберігання завдань.
* `tasks/forms.py` — форми створення завдань і фільтрації.
* `tasks/views.py` — обробники запитів і логіка застосунку.
* `tasks/urls.py` — маршрути застосунку.
* `tasks/admin.py` — підключення моделі до адміністративної панелі.
* `tasks/migrations/` — міграції структури бази даних.
* `templates/` — HTML-шаблони сторінок.
* `.gitignore` — список файлів, виключених із Git.

## Основні файли

**`task_tracking/settings.py`** — містить налаштування Django, підключені застосунки, middleware, конфігурацію шаблонів, SQLite, автентифікацію та перенаправлення після входу. Режим `DEBUG` увімкнено для розробки.

**`task_tracking/urls.py`** — підключає адміністративну панель Django та маршрути застосунку `tasks`.

**`tasks/models.py`** — визначає модель `Task`, яка містить назву, опис, статус, пріоритет і термін виконання завдання, а також зовнішній ключ `owner` для зв'язку з користувачем.

**`tasks/forms.py`** — містить `TaskFilterForm` для фільтрації та `TaskCreateForm` для створення й редагування завдань. Визначає доступні статуси та пріоритети й налаштовує поля форм.

**`tasks/views.py`** — обробляє запити користувачів, відображає списки та деталі завдань, реалізує створення, редагування й видалення завдань, реєстрацію та автентифікацію, а також фільтрацію.

**`tasks/urls.py`** — пов'язує URL-адреси з обробниками застосунку та визначає маршрути завдань, реєстрації, входу й виходу.

**`tasks/admin.py`** — реєструє модель `Task` в адміністративній панелі Django.

**`tasks/tests.py`** — файл для автоматизованих тестів застосунку.

## Шаблони та інтерфейс

* `templates/base.html` — основний HTML-шаблон із навігацією та загальною структурою сторінок.
* `templates/tasks/task_list.html` — список завдань і форма фільтрації.
* `templates/tasks/task_detail.html` — детальна інформація про вибране завдання.
* `templates/tasks/task_create.html` — форма створення завдання.
* `templates/tasks/task_update.html` — форма редагування завдання.
* `templates/tasks/task_delete.html` — підтвердження видалення завдання.
* `templates/auth/login.html` — сторінка входу.
* `templates/auth/register.html` — сторінка реєстрації.

Інтерфейс оформлено за допомогою CSS, вбудованого в `base.html`, і компонентів Bootstrap.

## Технології

* **Backend:** Python і Django.
* **Frontend:** HTML і CSS.
* **CSS-фреймворк:** Bootstrap 5.3.8 через CDN.
* **База даних:** SQLite.
* **Шаблони:** Django Template Language.
* **Автентифікація:** `django.contrib.auth` і сесії Django.
* **Форми:** Django Forms і ModelForm.
* **Контроль версій:** Git.

## Запуск проєкту

1. Встановити Python.
2. Перейти до папки проєкту.
3. Створити віртуальне середовище:

```bash
python -m venv venv
```

4. Активувати його:

```bash
venv\\Scripts\\activate
```

5. Встановити Django:

```bash
pip install django
```

6. Виконати міграції бази даних:

```bash
python manage.py migrate
```

7. Запустити локальний сервер:

```bash
python manage.py runserver
```

Потім відкрити в браузері адресу `http://127.0.0.1:8000/`.

</details>


<details>
<summary> Rusian/Русский </summary>

# Task Tracking

**Task Tracking** — веб-приложение на Django для создания и управления списком задач. Пользователь может добавлять задачи, просматривать подробную информацию, изменять их параметры, удалять записи и отслеживать выполнение.

## Основные возможности

**Управление задачами**
* Создание новых задач.
* Просмотр списка всех задач.
* Просмотр подробной информации об отдельной задаче.
* Редактирование существующих задач.
* Удаление задач с подтверждением действия.
* Добавление описания и срока выполнения.

**Статусы задач**
* `todo` — задача ожидает выполнения.
* `in_progress` — задача находится в процессе выполнения.
* `done` — задача выполнена.

**Приоритеты задач**
* `low` — низкий приоритет.
* `medium` — средний приоритет.
* `hight` — высокий приоритет.

**Фильтрация**
* Фильтрация задач по статусу и приоритету.
* Поиск задач по назначенному пользователю.
* Возможность комбинировать несколько фильтров.

**Учётные записи**
* Регистрация новых пользователей.
* Вход и выход из аккаунта.
* Использование встроенной системы авторизации Django.
* Автоматический вход пользователя после регистрации.

**Назначение исполнителей**
* Возможность назначить задачу определённому пользователю.
* Возможность просматривать исполнителя задачи.
* Отображение кнопок редактирования и удаления для пользователя, указанного исполнителем задачи.

## Демонстрация

<details>
<summary> Главная страница </summary>
<img width="427" height="272" alt="image" src="https://github.com/user-attachments/assets/6bfce856-e942-4099-9a29-bf910cd30486" />
</details>
<details>
<summary> Создание задачи </summary>
<img width="485" height="719" alt="Снимок экрана 2026-12-11 134030" src="https://github.com/user-attachments/assets/22be09e1-448c-4969-bea1-56f7727eceb7" />
</details>
<details>
<summary> Готовая задача </summary>
<img width="246" height="160" alt="image" src="https://github.com/user-attachments/assets/5accf4eb-c384-4440-8940-3dbec92c59dc" />
</details>
<details>
<summary> Вход/Регистрация </summary>
<img width="559" height="200" alt="image" src="https://github.com/user-attachments/assets/93762ed0-1a0e-45ca-a26d-a6f742055db4" />
<img width="484" height="237" alt="image" src="https://github.com/user-attachments/assets/24df4a02-2fe9-4ea8-888d-2b7cfa1608d5" />
</details>

## Структура проекта

* `manage.py` — запуск команд управления Django.
* `db.sqlite3` — база данных SQLite.
* `task_tracking/` — настройки проекта и основные URL-адреса.
* `tasks/` — основная логика приложения.
* `tasks/models.py` — модель хранения задач.
* `tasks/forms.py` — формы создания задач и фильтрации.
* `tasks/views.py` — обработчики запросов и логика приложения.
* `tasks/urls.py` — маршруты приложения.
* `tasks/admin.py` — подключение модели к административной панели.
* `tasks/migrations/` — миграции структуры базы данных.
* `templates/` — HTML-шаблоны страниц.
* `.gitignore` — список файлов, исключённых из Git.

## Основные файлы

**`task_tracking/settings.py`** — содержит настройки Django, подключённые приложения, middleware, конфигурацию шаблонов, SQLite, авторизацию и перенаправление после входа. Режим `DEBUG` включён для разработки.

**`task_tracking/urls.py`** — подключает административную панель Django и маршруты приложения `tasks`.

**`tasks/models.py`** — определяет модель `Task`, содержащую название, описание, статус, приоритет и срок выполнения задачи, а также внешний ключ `owner` для связи с пользователем.

**`tasks/forms.py`** — содержит `TaskFilterForm` для фильтрации и `TaskCreateForm` для создания и редактирования задач. Определяет доступные статусы и приоритеты и настраивает поля форм.

**`tasks/views.py`** — обрабатывает запросы пользователей, отображает списки и подробную информацию о задачах, реализует создание, редактирование и удаление задач, регистрацию и авторизацию, а также фильтрацию.

**`tasks/urls.py`** — связывает URL-адреса с обработчиками приложения и определяет маршруты задач, регистрации, входа и выхода.

**`tasks/admin.py`** — регистрирует модель `Task` в административной панели Django.

**`tasks/tests.py`** — файл для автоматических тестов приложения.

## Шаблоны и интерфейс

* `templates/base.html` — основной HTML-шаблон с навигацией и общей структурой страниц.
* `templates/tasks/task_list.html` — список задач и форма фильтрации.
* `templates/tasks/task_detail.html` — подробная информация о выбранной задаче.
* `templates/tasks/task_create.html` — форма создания задачи.
* `templates/tasks/task_update.html` — форма редактирования задачи.
* `templates/tasks/task_delete.html` — подтверждение удаления задачи.
* `templates/auth/login.html` — страница входа.
* `templates/auth/register.html` — страница регистрации.

Интерфейс оформлен с помощью CSS, встроенного в `base.html`, и компонентов Bootstrap.

## Технологии

* **Backend:** Python и Django.
* **Frontend:** HTML и CSS.
* **CSS-фреймворк:** Bootstrap 5.3.8 через CDN.
* **База данных:** SQLite.
* **Шаблоны:** Django Template Language.
* **Авторизация:** `django.contrib.auth` и сессии Django.
* **Формы:** Django Forms и ModelForm.
* **Контроль версий:** Git.

## Запуск проекта

1. Установить Python.
2. Перейти в папку проекта.
3. Создать виртуальное окружение:

```bash
python -m venv venv
```

4. Активировать его:

```bash
venv\\Scripts\\activate
```

5. Установить Django:

```bash
pip install django
```

6. Выполнить миграции базы данных:

```bash
python manage.py migrate
```

7. Запустить локальный сервер:

```bash
python manage.py runserver
```

Затем открыть в браузере адрес `http://127.0.0.1:8000/`.

</details>


<details>
<summary> German/Deutsch </summary>

# Task Tracking

**Task Tracking** ist eine Django-Webanwendung zum Erstellen und Verwalten einer Aufgabenliste. Benutzer können Aufgaben hinzufügen, detaillierte Informationen anzeigen, Eigenschaften bearbeiten, Einträge löschen und den Fortschritt verfolgen.

## Hauptfunktionen

**Aufgabenverwaltung**
* Neue Aufgaben erstellen.
* Alle Aufgaben anzeigen.
* Detaillierte Informationen zu einer Aufgabe anzeigen.
* Bestehende Aufgaben bearbeiten.
* Aufgaben nach einer Bestätigung löschen.
* Eine Beschreibung und ein Fälligkeitsdatum hinzufügen.

**Aufgabenstatus**
* `todo` — die Aufgabe wartet auf die Bearbeitung.
* `in_progress` — die Aufgabe wird gerade bearbeitet.
* `done` — die Aufgabe ist abgeschlossen.

**Aufgabenprioritäten**
* `low` — niedrige Priorität.
* `medium` — mittlere Priorität.
* `hight` — hohe Priorität.

**Filterung**
* Aufgaben nach Status und Priorität filtern.
* Aufgaben nach dem zugewiesenen Benutzer suchen.
* Mehrere Filter kombinieren.

**Benutzerkonten**
* Neue Benutzer registrieren.
* An- und abmelden.
* Das integrierte Authentifizierungssystem von Django verwenden.
* Den Benutzer nach der Registrierung automatisch anmelden.

**Zuweisung von Verantwortlichen**
* Eine Aufgabe einem bestimmten Benutzer zuweisen.
* Den zuständigen Benutzer einer Aufgabe anzeigen.
* Bearbeiten- und Löschen-Schaltflächen für den der Aufgabe zugewiesenen Benutzer anzeigen.

## Demo

<details>
<summary> Startseite </summary>
<img width="427" height="272" alt="image" src="https://github.com/user-attachments/assets/6bfce856-e942-4099-9a29-bf910cd30486" />
</details>
<details>
<summary> Aufgabe erstellen </summary>
<img width="485" height="719" alt="Screenshot 2026-12-11 134030" src="https://github.com/user-attachments/assets/22be09e1-448c-4969-bea1-56f7727eceb7" />
</details>
<details>
<summary> Abgeschlossene Aufgabe </summary>
<img width="246" height="160" alt="image" src="https://github.com/user-attachments/assets/5accf4eb-c384-4440-8940-3dbec92c59dc" />
</details>
<details>
<summary> Anmeldung/Registrierung </summary>
<img width="559" height="200" alt="image" src="https://github.com/user-attachments/assets/93762ed0-1a0e-45ca-a26d-a6f742055db4" />
<img width="484" height="237" alt="image" src="https://github.com/user-attachments/assets/24df4a02-2fe9-4ea8-888d-2b7cfa1608d5" />
</details>

## Projektstruktur

* `manage.py` — führt Django-Verwaltungsbefehle aus.
* `db.sqlite3` — SQLite-Datenbank.
* `task_tracking/` — Projekteinstellungen und zentrale URL-Konfiguration.
* `tasks/` — Hauptlogik der Anwendung.
* `tasks/models.py` — Datenmodell für Aufgaben.
* `tasks/forms.py` — Formulare zum Erstellen und Filtern von Aufgaben.
* `tasks/views.py` — Anfrage-Handler und Anwendungslogik.
* `tasks/urls.py` — Anwendungsrouten.
* `tasks/admin.py` — registriert das Modell im Administrationspanel.
* `tasks/migrations/` — Migrationen der Datenbankstruktur.
* `templates/` — HTML-Seitenvorlagen.
* `.gitignore` — Liste der von Git ausgeschlossenen Dateien.

## Wichtige Dateien

**`task_tracking/settings.py`** — enthält Django-Einstellungen, installierte Anwendungen, Middleware, Vorlagenkonfiguration, SQLite-Einstellungen, Authentifizierung und Weiterleitungen nach der Anmeldung. Der Entwicklungsmodus `DEBUG` ist aktiviert.

**`task_tracking/urls.py`** — bindet das Django-Administrationspanel und die Routen der Anwendung `tasks` ein.

**`tasks/models.py`** — definiert das Modell `Task` mit Titel, Beschreibung, Status, Priorität und Fälligkeitsdatum sowie dem Fremdschlüssel `owner`, der die Aufgabe mit einem Benutzer verknüpft.

**`tasks/forms.py`** — enthält `TaskFilterForm` zum Filtern und `TaskCreateForm` zum Erstellen und Bearbeiten von Aufgaben. Legt verfügbare Status- und Prioritätswerte fest und konfiguriert Formularfelder.

**`tasks/views.py`** — verarbeitet Benutzeranfragen, zeigt Aufgabenlisten und Details an, implementiert das Erstellen, Bearbeiten und Löschen von Aufgaben, Registrierung und Authentifizierung sowie die Filterung.

**`tasks/urls.py`** — ordnet URL-Adressen den Anwendungs-Handlern zu und definiert Routen für Aufgaben, Registrierung, Anmeldung und Abmeldung.

**`tasks/admin.py`** — registriert das Modell `Task` im Django-Administrationspanel.

**`tasks/tests.py`** — Datei für automatisierte Anwendungstests.

## Vorlagen und Benutzeroberfläche

* `templates/base.html` — zentrale HTML-Vorlage mit Navigation und gemeinsamem Seitenaufbau.
* `templates/tasks/task_list.html` — Aufgabenliste und Filterformular.
* `templates/tasks/task_detail.html` — Details zur ausgewählten Aufgabe.
* `templates/tasks/task_create.html` — Formular zum Erstellen einer Aufgabe.
* `templates/tasks/task_update.html` — Formular zum Bearbeiten einer Aufgabe.
* `templates/tasks/task_delete.html` — Bestätigung zum Löschen einer Aufgabe.
* `templates/auth/login.html` — Anmeldeseite.
* `templates/auth/register.html` — Registrierungsseite.

Die Benutzeroberfläche verwendet CSS aus `base.html` und Bootstrap-Komponenten.

## Technologien

* **Backend:** Python und Django.
* **Frontend:** HTML und CSS.
* **CSS-Framework:** Bootstrap 5.3.8 über CDN.
* **Datenbank:** SQLite.
* **Vorlagen:** Django Template Language.
* **Authentifizierung:** `django.contrib.auth` und Django-Sitzungen.
* **Formulare:** Django Forms und ModelForm.
* **Versionskontrolle:** Git.

## Projekt starten

1. Python installieren.
2. In das Projektverzeichnis wechseln.
3. Eine virtuelle Umgebung erstellen:

```bash
python -m venv venv
```

4. Die virtuelle Umgebung aktivieren:

```bash
venv\\Scripts\\activate
```

5. Django installieren:

```bash
pip install django
```

6. Datenbankmigrationen ausführen:

```bash
python manage.py migrate
```

7. Den lokalen Server starten:

```bash
python manage.py runserver
```

Anschließend `http://127.0.0.1:8000/` im Browser öffnen.

</details>


<details>
<summary> French/Français </summary>

# Task Tracking

**Task Tracking** est une application web développée avec Django permettant de créer et de gérer une liste de tâches. L'utilisateur peut ajouter des tâches, consulter leurs informations détaillées, modifier leurs paramètres, supprimer des entrées et suivre leur avancement.

## Fonctionnalités principales

**Gestion des tâches**
* Créer de nouvelles tâches.
* Consulter la liste de toutes les tâches.
* Afficher les informations détaillées d'une tâche.
* Modifier les tâches existantes.
* Supprimer des tâches après confirmation.
* Ajouter une description et une date limite.

**Statuts des tâches**
* `todo` — la tâche est en attente.
* `in_progress` — la tâche est en cours.
* `done` — la tâche est terminée.

**Priorités des tâches**
* `low` — priorité faible.
* `medium` — priorité moyenne.
* `hight` — priorité élevée.

**Filtres**
* Filtrer les tâches par statut et par priorité.
* Rechercher les tâches par utilisateur assigné.
* Combiner plusieurs filtres.

**Comptes utilisateurs**
* Inscrire de nouveaux utilisateurs.
* Se connecter et se déconnecter.
* Utiliser le système d'authentification intégré de Django.
* Connecter automatiquement l'utilisateur après son inscription.

**Attribution des tâches**
* Attribuer une tâche à un utilisateur précis.
* Consulter l'utilisateur responsable d'une tâche.
* Afficher les boutons de modification et de suppression pour l'utilisateur assigné à la tâche.

## Démonstration

<details>
<summary> Page d'accueil </summary>
<img width="427" height="272" alt="image" src="https://github.com/user-attachments/assets/6bfce856-e942-4099-9a29-bf910cd30486" />
</details>
<details>
<summary> Création d'une tâche </summary>
<img width="485" height="719" alt="Capture d'écran 2026-12-11 134030" src="https://github.com/user-attachments/assets/22be09e1-448c-4969-bea1-56f7727eceb7" />
</details>
<details>
<summary> Tâche terminée </summary>
<img width="246" height="160" alt="image" src="https://github.com/user-attachments/assets/5accf4eb-c384-4440-8940-3dbec92c59dc" />
</details>
<details>
<summary> Connexion/Inscription </summary>
<img width="559" height="200" alt="image" src="https://github.com/user-attachments/assets/93762ed0-1a0e-45ca-a26d-a6f742055db4" />
<img width="484" height="237" alt="image" src="https://github.com/user-attachments/assets/24df4a02-2fe9-4ea8-888d-2b7cfa1608d5" />
</details>

## Structure du projet

* `manage.py` — exécute les commandes de gestion de Django.
* `db.sqlite3` — base de données SQLite.
* `task_tracking/` — paramètres du projet et configuration principale des URL.
* `tasks/` — logique principale de l'application.
* `tasks/models.py` — modèle de données des tâches.
* `tasks/forms.py` — formulaires de création et de filtrage des tâches.
* `tasks/views.py` — gestionnaires de requêtes et logique de l'application.
* `tasks/urls.py` — routes de l'application.
* `tasks/admin.py` — enregistre le modèle dans le panneau d'administration.
* `tasks/migrations/` — migrations de la structure de la base de données.
* `templates/` — modèles des pages HTML.
* `.gitignore` — liste des fichiers exclus de Git.

## Fichiers principaux

**`task_tracking/settings.py`** — contient les paramètres de Django, les applications installées, les middlewares, la configuration des modèles, SQLite, l'authentification et les redirections après connexion. Le mode `DEBUG` est activé pour le développement.

**`task_tracking/urls.py`** — connecte le panneau d'administration Django et les routes de l'application `tasks`.

**`tasks/models.py`** — définit le modèle `Task`, qui contient le titre, la description, le statut, la priorité et la date limite de la tâche, ainsi que la clé étrangère `owner` reliant la tâche à un utilisateur.

**`tasks/forms.py`** — contient `TaskFilterForm` pour le filtrage et `TaskCreateForm` pour créer et modifier les tâches. Définit les statuts et priorités disponibles et configure les champs des formulaires.

**`tasks/views.py`** — traite les requêtes des utilisateurs, affiche les listes et les détails des tâches, gère leur création, modification et suppression, met en œuvre l'inscription et l'authentification, et applique les filtres.

**`tasks/urls.py`** — associe les URL aux gestionnaires de l'application et définit les routes des tâches, de l'inscription, de la connexion et de la déconnexion.

**`tasks/admin.py`** — enregistre le modèle `Task` dans le panneau d'administration Django.

**`tasks/tests.py`** — fichier destiné aux tests automatisés de l'application.

## Modèles et interface

* `templates/base.html` — modèle HTML principal contenant la navigation et la structure commune des pages.
* `templates/tasks/task_list.html` — liste des tâches et formulaire de filtrage.
* `templates/tasks/task_detail.html` — informations détaillées sur la tâche sélectionnée.
* `templates/tasks/task_create.html` — formulaire de création d'une tâche.
* `templates/tasks/task_update.html` — formulaire de modification d'une tâche.
* `templates/tasks/task_delete.html` — confirmation de suppression d'une tâche.
* `templates/auth/login.html` — page de connexion.
* `templates/auth/register.html` — page d'inscription.

L'interface utilise le CSS intégré dans `base.html` et les composants Bootstrap.

## Technologies

* **Backend :** Python et Django.
* **Frontend :** HTML et CSS.
* **Framework CSS :** Bootstrap 5.3.8 via CDN.
* **Base de données :** SQLite.
* **Modèles :** Django Template Language.
* **Authentification :** `django.contrib.auth` et sessions Django.
* **Formulaires :** Django Forms et ModelForm.
* **Gestion de versions :** Git.

## Lancer le projet

1. Installer Python.
2. Accéder au dossier du projet.
3. Créer un environnement virtuel :

```bash
python -m venv venv
```

4. Activer l'environnement virtuel :

```bash
venv\\Scripts\\activate
```

5. Installer Django :

```bash
pip install django
```

6. Appliquer les migrations de la base de données :

```bash
python manage.py migrate
```

7. Démarrer le serveur local :

```bash
python manage.py runserver
```

Ouvrir ensuite `http://127.0.0.1:8000/` dans le navigateur.

</details>


<details>
<summary> Polish/Polski </summary>

# Task Tracking

**Task Tracking** to aplikacja internetowa oparta na Django, służąca do tworzenia listy zadań i zarządzania nią. Użytkownik może dodawać zadania, wyświetlać szczegółowe informacje, edytować ich właściwości, usuwać wpisy i śledzić postępy.

## Główne funkcje

**Zarządzanie zadaniami**
* Tworzenie nowych zadań.
* Wyświetlanie listy wszystkich zadań.
* Wyświetlanie szczegółowych informacji o pojedynczym zadaniu.
* Edytowanie istniejących zadań.
* Usuwanie zadań po potwierdzeniu.
* Dodawanie opisu i terminu wykonania.

**Statusy zadań**
* `todo` — zadanie oczekuje na wykonanie.
* `in_progress` — zadanie jest w trakcie realizacji.
* `done` — zadanie zostało ukończone.

**Priorytety zadań**
* `low` — niski priorytet.
* `medium` — średni priorytet.
* `hight` — wysoki priorytet.

**Filtrowanie**
* Filtrowanie zadań według statusu i priorytetu.
* Wyszukiwanie zadań według przypisanego użytkownika.
* Możliwość łączenia kilku filtrów.

**Konta użytkowników**
* Rejestracja nowych użytkowników.
* Logowanie i wylogowywanie.
* Korzystanie z wbudowanego systemu uwierzytelniania Django.
* Automatyczne logowanie użytkownika po rejestracji.

**Przypisywanie wykonawców**
* Możliwość przypisania zadania określonemu użytkownikowi.
* Możliwość wyświetlenia osoby przypisanej do zadania.
* Wyświetlanie przycisków edycji i usuwania użytkownikowi przypisanemu do zadania.

## Prezentacja

<details>
<summary> Strona główna </summary>
<img width="427" height="272" alt="image" src="https://github.com/user-attachments/assets/6bfce856-e942-4099-9a29-bf910cd30486" />
</details>
<details>
<summary> Tworzenie zadania </summary>
<img width="485" height="719" alt="Zrzut ekranu 2026-12-11 134030" src="https://github.com/user-attachments/assets/22be09e1-448c-4969-bea1-56f7727eceb7" />
</details>
<details>
<summary> Ukończone zadanie </summary>
<img width="246" height="160" alt="image" src="https://github.com/user-attachments/assets/5accf4eb-c384-4440-8940-3dbec92c59dc" />
</details>
<details>
<summary> Logowanie/Rejestracja </summary>
<img width="559" height="200" alt="image" src="https://github.com/user-attachments/assets/93762ed0-1a0e-45ca-a26d-a6f742055db4" />
<img width="484" height="237" alt="image" src="https://github.com/user-attachments/assets/24df4a02-2fe9-4ea8-888d-2b7cfa1608d5" />
</details>

## Struktura projektu

* `manage.py` — uruchamianie poleceń zarządzających Django.
* `db.sqlite3` — baza danych SQLite.
* `task_tracking/` — ustawienia projektu i główna konfiguracja adresów URL.
* `tasks/` — główna logika aplikacji.
* `tasks/models.py` — model danych zadań.
* `tasks/forms.py` — formularze tworzenia i filtrowania zadań.
* `tasks/views.py` — obsługa żądań i logika aplikacji.
* `tasks/urls.py` — trasy aplikacji.
* `tasks/admin.py` — rejestracja modelu w panelu administracyjnym.
* `tasks/migrations/` — migracje struktury bazy danych.
* `templates/` — szablony stron HTML.
* `.gitignore` — lista plików wykluczonych z Git.

## Najważniejsze pliki

**`task_tracking/settings.py`** — zawiera ustawienia Django, zainstalowane aplikacje, middleware, konfigurację szablonów, SQLite, uwierzytelnianie i przekierowania po zalogowaniu. Tryb `DEBUG` jest włączony na potrzeby programowania.

**`task_tracking/urls.py`** — podłącza panel administracyjny Django i trasy aplikacji `tasks`.

**`tasks/models.py`** — definiuje model `Task`, który przechowuje nazwę, opis, status, priorytet i termin wykonania zadania, a także klucz obcy `owner` łączący zadanie z użytkownikiem.

**`tasks/forms.py`** — zawiera `TaskFilterForm` do filtrowania oraz `TaskCreateForm` do tworzenia i edytowania zadań. Określa dostępne statusy i priorytety oraz konfiguruje pola formularzy.

**`tasks/views.py`** — obsługuje żądania użytkowników, wyświetla listy i szczegóły zadań, realizuje tworzenie, edytowanie i usuwanie zadań, rejestrację i uwierzytelnianie oraz filtrowanie.

**`tasks/urls.py`** — łączy adresy URL z funkcjami obsługującymi aplikację i definiuje trasy zadań, rejestracji, logowania i wylogowywania.

**`tasks/admin.py`** — rejestruje model `Task` w panelu administracyjnym Django.

**`tasks/tests.py`** — plik przeznaczony do automatycznych testów aplikacji.

## Szablony i interfejs

* `templates/base.html` — główny szablon HTML zawierający nawigację i wspólną strukturę stron.
* `templates/tasks/task_list.html` — lista zadań i formularz filtrowania.
* `templates/tasks/task_detail.html` — szczegółowe informacje o wybranym zadaniu.
* `templates/tasks/task_create.html` — formularz tworzenia zadania.
* `templates/tasks/task_update.html` — formularz edycji zadania.
* `templates/tasks/task_delete.html` — potwierdzenie usunięcia zadania.
* `templates/auth/login.html` — strona logowania.
* `templates/auth/register.html` — strona rejestracji.

Interfejs wykorzystuje CSS osadzony w `base.html` oraz komponenty Bootstrap.

## Technologie

* **Backend:** Python i Django.
* **Frontend:** HTML i CSS.
* **Framework CSS:** Bootstrap 5.3.8 przez CDN.
* **Baza danych:** SQLite.
* **Szablony:** Django Template Language.
* **Uwierzytelnianie:** `django.contrib.auth` i sesje Django.
* **Formularze:** Django Forms i ModelForm.
* **Kontrola wersji:** Git.

## Uruchamianie projektu

1. Zainstalować Python.
2. Przejść do katalogu projektu.
3. Utworzyć środowisko wirtualne:

```bash
python -m venv venv
```

4. Aktywować środowisko:

```bash
venv\\Scripts\\activate
```

5. Zainstalować Django:

```bash
pip install django
```

6. Wykonać migracje bazy danych:

```bash
python manage.py migrate
```

7. Uruchomić lokalny serwer:

```bash
python manage.py runserver
```

Następnie otworzyć w przeglądarce adres `http://127.0.0.1:8000/`.

</details>


<details>
<summary> Spanish/Español </summary>

# Task Tracking

**Task Tracking** es una aplicación web desarrollada con Django para crear y gestionar una lista de tareas. El usuario puede añadir tareas, consultar información detallada, modificar sus propiedades, eliminar registros y realizar un seguimiento del progreso.

## Funcionalidades principales

**Gestión de tareas**
* Crear nuevas tareas.
* Consultar la lista de todas las tareas.
* Ver información detallada de una tarea.
* Editar tareas existentes.
* Eliminar tareas después de confirmar la acción.
* Añadir una descripción y una fecha límite.

**Estados de las tareas**
* `todo` — la tarea está pendiente.
* `in_progress` — la tarea está en proceso.
* `done` — la tarea está completada.

**Prioridades de las tareas**
* `low` — prioridad baja.
* `medium` — prioridad media.
* `hight` — prioridad alta.

**Filtros**
* Filtrar tareas por estado y prioridad.
* Buscar tareas por el usuario asignado.
* Combinar varios filtros.

**Cuentas de usuario**
* Registrar nuevos usuarios.
* Iniciar y cerrar sesión.
* Utilizar el sistema de autenticación integrado de Django.
* Iniciar sesión automáticamente después del registro.

**Asignación de responsables**
* Asignar una tarea a un usuario específico.
* Consultar quién es el responsable de una tarea.
* Mostrar los botones de edición y eliminación al usuario asignado a la tarea.

## Demostración

<details>
<summary> Página principal </summary>
<img width="427" height="272" alt="image" src="https://github.com/user-attachments/assets/6bfce856-e942-4099-9a29-bf910cd30486" />
</details>
<details>
<summary> Creación de una tarea </summary>
<img width="485" height="719" alt="Captura de pantalla 2026-12-11 134030" src="https://github.com/user-attachments/assets/22be09e1-448c-4969-bea1-56f7727eceb7" />
</details>
<details>
<summary> Tarea completada </summary>
<img width="246" height="160" alt="image" src="https://github.com/user-attachments/assets/5accf4eb-c384-4440-8940-3dbec92c59dc" />
</details>
<details>
<summary> Inicio de sesión/Registro </summary>
<img width="559" height="200" alt="image" src="https://github.com/user-attachments/assets/93762ed0-1a0e-45ca-a26d-a6f742055db4" />
<img width="484" height="237" alt="image" src="https://github.com/user-attachments/assets/24df4a02-2fe9-4ea8-888d-2b7cfa1608d5" />
</details>

## Estructura del proyecto

* `manage.py` — ejecuta los comandos de administración de Django.
* `db.sqlite3` — base de datos SQLite.
* `task_tracking/` — configuración del proyecto y configuración principal de URL.
* `tasks/` — lógica principal de la aplicación.
* `tasks/models.py` — modelo de datos de las tareas.
* `tasks/forms.py` — formularios para crear y filtrar tareas.
* `tasks/views.py` — controladores de solicitudes y lógica de la aplicación.
* `tasks/urls.py` — rutas de la aplicación.
* `tasks/admin.py` — registra el modelo en el panel de administración.
* `tasks/migrations/` — migraciones de la estructura de la base de datos.
* `templates/` — plantillas de páginas HTML.
* `.gitignore` — lista de archivos excluidos de Git.

## Archivos principales

**`task_tracking/settings.py`** — contiene la configuración de Django, las aplicaciones instaladas, el middleware, las plantillas, SQLite, la autenticación y las redirecciones después de iniciar sesión. El modo `DEBUG` está activado para el desarrollo.

**`task_tracking/urls.py`** — conecta el panel de administración de Django e incluye las rutas de la aplicación `tasks`.

**`tasks/models.py`** — define el modelo `Task`, que contiene el título, la descripción, el estado, la prioridad y la fecha límite de la tarea, además de la clave externa `owner` que la relaciona con un usuario.

**`tasks/forms.py`** — contiene `TaskFilterForm` para filtrar y `TaskCreateForm` para crear y editar tareas. Define los estados y prioridades disponibles y configura los campos de los formularios.

**`tasks/views.py`** — procesa las solicitudes de los usuarios, muestra listas y detalles de tareas, implementa su creación, edición y eliminación, el registro y la autenticación, y aplica los filtros.

**`tasks/urls.py`** — vincula las direcciones URL con los controladores de la aplicación y define las rutas de tareas, registro, inicio y cierre de sesión.

**`tasks/admin.py`** — registra el modelo `Task` en el panel de administración de Django.

**`tasks/tests.py`** — archivo destinado a las pruebas automatizadas de la aplicación.

## Plantillas e interfaz

* `templates/base.html` — plantilla HTML principal con navegación y estructura común de las páginas.
* `templates/tasks/task_list.html` — lista de tareas y formulario de filtros.
* `templates/tasks/task_detail.html` — información detallada de la tarea seleccionada.
* `templates/tasks/task_create.html` — formulario para crear una tarea.
* `templates/tasks/task_update.html` — formulario para editar una tarea.
* `templates/tasks/task_delete.html` — confirmación para eliminar una tarea.
* `templates/auth/login.html` — página de inicio de sesión.
* `templates/auth/register.html` — página de registro.

La interfaz utiliza CSS integrado en `base.html` y componentes de Bootstrap.

## Tecnologías

* **Backend:** Python y Django.
* **Frontend:** HTML y CSS.
* **Framework CSS:** Bootstrap 5.3.8 mediante CDN.
* **Base de datos:** SQLite.
* **Plantillas:** Django Template Language.
* **Autenticación:** `django.contrib.auth` y sesiones de Django.
* **Formularios:** Django Forms y ModelForm.
* **Control de versiones:** Git.

## Ejecución del proyecto

1. Instalar Python.
2. Acceder a la carpeta del proyecto.
3. Crear un entorno virtual:

```bash
python -m venv venv
```

4. Activar el entorno virtual:

```bash
venv\\Scripts\\activate
```

5. Instalar Django:

```bash
pip install django
```

6. Aplicar las migraciones de la base de datos:

```bash
python manage.py migrate
```

7. Iniciar el servidor local:

```bash
python manage.py runserver
```

A continuación, abrir `http://127.0.0.1:8000/` en el navegador.

</details>

