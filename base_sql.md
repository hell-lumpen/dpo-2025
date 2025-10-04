# DDL-скрипты

Напомню, что эти скрипты отвечают за описание структуры, в которой будут храниться наши данные

---

## 1. Таблица `faculties` — факультеты

```sql
CREATE TABLE faculties (
    faculty_id SERIAL PRIMARY KEY,           -- Уникальный идентификатор факультета.
                                             -- SERIAL = автоинкремент (целое число, увеличивается автоматически).
                                             -- PRIMARY KEY = уникальность + обязательность.
    faculty_name VARCHAR(100) NOT NULL UNIQUE, -- Название факультета.
                                               -- VARCHAR(100) = строка до 100 символов.
                                               -- NOT NULL = обязательно нужно заполнить.
                                               -- UNIQUE = названия факультетов не могут повторяться.
    dean_name VARCHAR(100),                  -- ФИО декана факультета.
                                             -- Необязательное поле (NULL допускается).
    office_location VARCHAR(50)              -- Номер кабинета/адрес деканата.
);
```

---

## 2. Таблица `departments` — кафедры

```sql
CREATE TABLE departments (
    department_id SERIAL PRIMARY KEY,       -- Уникальный идентификатор кафедры.
    department_name VARCHAR(100) NOT NULL,  -- Название кафедры, обязательное поле.
    faculty_id INT REFERENCES faculties(faculty_id) ON DELETE SET NULL,
                                            -- Внешний ключ, связывает кафедру с факультетом.
                                            -- REFERENCES faculties(faculty_id) = ссылка на таблицу факультетов.
                                            -- ON DELETE SET NULL = если факультет удалён,
                                            --                     у кафедры поле faculty_id станет NULL,
                                            --                     чтобы не потерять запись о кафедре.
    office VARCHAR(50)                       -- Кабинет/офис кафедры.
);
```

---

## 3. Таблица `teachers` — преподаватели

```sql
CREATE TABLE teachers (
    teacher_id SERIAL PRIMARY KEY,           -- Уникальный идентификатор преподавателя.
    full_name VARCHAR(100) NOT NULL,         -- Полное имя, обязательно для заполнения.
    email VARCHAR(100) UNIQUE,               -- Электронная почта.
                                             -- UNIQUE = нельзя зарегистрировать двух преподавателей с одним email.
    hire_date DATE NOT NULL,                 -- Дата найма, обязательное поле.
    position VARCHAR(50),                    -- Должность (например, доцент, профессор).
    phone CHAR(11),                          -- Телефон (ровно 11 символов, например 79101234567).
    department_id INT REFERENCES departments(department_id) ON DELETE SET NULL
                                             -- Внешний ключ: кафедра, на которой работает преподаватель.
                                             -- ON DELETE SET NULL = если кафедра удалена,
                                             --                      у преподавателя department_id обнулится.
);
```

---

## 4. Таблица `student_groups` — учебные группы

```sql
CREATE TABLE student_groups (
    group_id SERIAL PRIMARY KEY,             -- Уникальный ID группы.
    group_name VARCHAR(20) NOT NULL UNIQUE,  -- Название группы (например, "МТ-101").
                                             -- NOT NULL = обязательно.
                                             -- UNIQUE = две группы не могут иметь одинаковое имя.
    faculty_id INT REFERENCES faculties(faculty_id) ON DELETE CASCADE,
                                             -- Внешний ключ: принадлежность к факультету.
                                             -- ON DELETE CASCADE = если факультет удалён,
                                             --                     все группы этого факультета тоже удаляются.
    specialization VARCHAR(100)              -- Специализация (например, "Прикладная математика").
);
```

---

## 5. Таблица `students` — студенты

```sql
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,           -- Уникальный ID студента.
    full_name VARCHAR(100) NOT NULL,         -- ФИО студента.
    birth_date DATE NOT NULL,                -- Дата рождения, обязательно.
    gender CHAR(1) CHECK (gender IN ('M','F')),
                                             -- Пол студента.
                                             -- CHAR(1) = ровно 1 символ.
                                             -- CHECK ограничивает ввод только 'M' или 'F'.
    email VARCHAR(100) UNIQUE,               -- Электронная почта, должна быть уникальной.
    phone CHAR(11),                          -- Телефон в формате 7910xxxxxxx.
    enrollment_date DATE DEFAULT CURRENT_DATE,
                                             -- Дата поступления, по умолчанию текущая дата.
    status VARCHAR(20) DEFAULT 'активен',    -- Статус студента, например: "активен", "отчислен".
                                             -- По умолчанию "активен".
    group_id INT REFERENCES student_groups(group_id) ON DELETE SET NULL
                                             -- Группа студента.
                                             -- ON DELETE SET NULL = если группа удалена,
                                             --                      студент остаётся, но без привязки к группе.
);
```

---

## 6. Таблица `courses` — курсы

```sql
CREATE TABLE courses (
    course_id SERIAL PRIMARY KEY,            -- Уникальный ID курса.
    course_name VARCHAR(100) NOT NULL,       -- Название курса (например, "Математика").
    description TEXT,                        -- Подробное описание курса.
    course_type VARCHAR(20) CHECK (course_type IN ('Лекция','Лабораторная','Семинар')),
                                             -- Тип курса.
                                             -- VARCHAR(20) = строка до 20 символов.
                                             -- CHECK ограничивает выбор только тремя значениями.
    teacher_id INT REFERENCES teachers(teacher_id) ON DELETE SET NULL,
                                             -- Преподаватель, ведущий курс.
                                             -- ON DELETE SET NULL = если преподаватель удалён,
                                             --                      курс остаётся, но без привязки.
    end_date DATE                            -- Дата окончания курса.
);
```

---

## 7. Таблица `enrollments` — записи студентов на курсы

```sql
CREATE TABLE enrollments (
    enrollment_id SERIAL PRIMARY KEY,        -- Уникальный ID записи о зачислении.
    student_id INT REFERENCES students(student_id) ON DELETE CASCADE,
                                             -- Студент, который записан на курс.
                                             -- ON DELETE CASCADE = если студент удалён,
                                             --                     его записи тоже удаляются.
    course_id INT REFERENCES courses(course_id) ON DELETE CASCADE,
                                             -- Курс, на который записан студент.
                                             -- ON DELETE CASCADE = если курс удалён,
                                             --                     все записи студентов на него тоже удаляются.
    enrollment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                                             -- Дата и время записи, по умолчанию "сейчас".
    grade NUMERIC(4,2) CHECK (grade >= 0 AND grade <= 10),
                                             -- Оценка по курсу.
                                             -- NUMERIC(4,2) = до 4 цифр, из них 2 после запятой (например, 9.75).
                                             -- CHECK гарантирует, что оценка только от 0 до 10.
    status VARCHAR(20) DEFAULT 'зачислен'    -- Статус записи: например, "зачислен", "отчислен", "завершён".
);
```

---

# Резюмируя по ограничениям и типам:

* **SERIAL + PRIMARY KEY** — уникальные идентификаторы.
* **NOT NULL** — обязательные поля.
* **UNIQUE** — предотвращает дублирование (например, email, название группы).
* **CHECK** — ограничение значений (пол, тип курса, диапазон оценок).
* **DEFAULT** — значение по умолчанию (например, статус студента).
* **REFERENCES ... ON DELETE** — внешний ключ и поведение при удалении:

  * `CASCADE` = удаляет связанные записи.
  * `SET NULL` = обнуляет ссылку, но сохраняет запись.
 
# Скрипты для наполнения БД данными (DML-скрипты, INSERT)


## 1. Таблица `faculties` — вставка факультетов

```sql
INSERT INTO faculties (faculty_name, dean_name, office_location)
VALUES
('Факультет информационных технологий', 'Петров А.В.', 'ауд. 101'),
('Экономический факультет', 'Сидорова И.П.', 'ауд. 202');
```

* `faculty_name` — название факультета. Оно **NOT NULL** и **UNIQUE**, поэтому названия не должны повторяться.
* `dean_name` — ФИО декана факультета. Поле необязательное, но мы заполняем.
* `office_location` — кабинет деканата (здесь "ауд. 101" и "ауд. 202").

Вставлены два факультета: ИТ и Экономический. Если попытаться вставить факультет с таким же названием, будет ошибка из-за **UNIQUE**.

---

## 2. Таблица `departments` — вставка кафедр

```sql
INSERT INTO departments (department_name, faculty_id, office)
VALUES
('Кафедра программирования', 1, 'ауд. 105'),
('Кафедра баз данных', 1, 'ауд. 106'),
('Кафедра экономики', 2, 'ауд. 210');
```

* `department_name` — название кафедры.
* `faculty_id` — внешний ключ на таблицу `faculties`.

  * Здесь `1` = факультет ИТ, `2` = факультет экономики.
  * Если указать несуществующий `faculty_id`, произойдёт ошибка внешнего ключа (**FOREIGN KEY violation**).
* `office` — кабинет кафедры.

Созданы три кафедры: две на ИТ-факультете, одна на экономическом.

---

## 3. Таблица `teachers` — вставка преподавателей

```sql
INSERT INTO teachers (full_name, email, hire_date, position, phone, department_id)
VALUES
('Иван Иванович Иванов', 'ivanov@univ.ru', '2015-08-01', 'Доцент', '79101234567', 1),
('Мария Сергеевна Смирнова', 'smirnova@univ.ru', '2018-02-15', 'Профессор', '79107654321', 2);
```

* `full_name` — ФИО преподавателя (**NOT NULL**).
* `email` — уникальная почта (**UNIQUE**). Ошибка при повторении.
* `hire_date` — дата найма, обязательна.
* `position` — должность (например, доцент).
* `phone` — телефон (строго 11 символов, так как `CHAR(11)`).
* `department_id` — внешний ключ: кафедра, где работает преподаватель.

  * Иванов работает на кафедре программирования (id=1).
  * Смирнова — на кафедре баз данных (id=2).

Если удалить кафедру, то у преподавателей поле `department_id` станет `NULL` (правило **ON DELETE SET NULL**).

---

## 4. Таблица `student_groups` — вставка групп студентов

```sql
INSERT INTO student_groups (group_name, faculty_id, specialization)
VALUES
('ИТ-101', 1, 'Программирование'),
('ЭК-201', 2, 'Экономика');
```

* `group_name` — имя группы (**UNIQUE**, повторить нельзя).
* `faculty_id` — ссылка на факультет: 1 = ИТ, 2 = Экономический.
* `specialization` — профиль обучения (например, "Программирование").

Если удалить факультет, группы удалятся автоматически (**ON DELETE CASCADE**).

---

## 5. Таблица `students` — вставка студентов

```sql
INSERT INTO students (full_name, birth_date, gender, email, phone, group_id)
VALUES
('Алексей Кузнецов', '2002-06-15', 'M', 'kuznetsov@univ.ru', '79101112233', 1),
('Елена Петрова', '2001-12-01', 'F', 'petrova@univ.ru', '79104445566', 2),
('Дмитрий Смирнов', '2003-03-20', 'M', 'dmitry.s@univ.ru', '79105556677', 1);
```

* `full_name` — ФИО студента (**NOT NULL**).
* `birth_date` — дата рождения (**NOT NULL**).
* `gender` — пол, ограничение **CHECK (M/F)**. Ошибка при вставке других значений.
* `email` — уникальный email (**UNIQUE**).
* `phone` — телефон (строго 11 символов).
* `group_id` — внешний ключ на группу.

Вставлено 3 студента:

* Алексей и Дмитрий — из группы ИТ-101 (id=1).
* Елена — из группы ЭК-201 (id=2).

Если удалить группу, у студентов поле `group_id` станет `NULL` (правило **ON DELETE SET NULL**).

---

## 6. Таблица `courses` — вставка курсов

```sql
INSERT INTO courses (course_name, description, course_type, teacher_id, end_date)
VALUES
('Базы данных', 'Основы SQL и проектирования баз данных', 'Лекция', 2, '2025-12-20'),
('Алгоритмы и структуры данных', 'Классические алгоритмы и структуры данных', 'Лекция', 1, '2025-12-15'),
('Финансовый анализ', 'Методы анализа финансовой отчетности', 'Семинар', 2, '2025-11-30');
```

* `course_name` — название курса (**NOT NULL**).
* `description` — описание курса.
* `course_type` — ограничение **CHECK** (только "Лекция", "Семинар" или "Лабораторная").
* `teacher_id` — внешний ключ: преподаватель.
* `end_date` — дата окончания курса.

Вставлены 3 курса:

* "Базы данных" (ведёт преподаватель id=2 — Смирнова).
* "Алгоритмы" (ведёт преподаватель id=1 — Иванов).
* "Финансовый анализ" (тоже Смирнова).

---

## 7. Таблица `enrollments` — вставка записей студентов на курсы

```sql
INSERT INTO enrollments (student_id, course_id, grade, status)
VALUES
(1, 1, 9.5, 'зачислен'),
(1, 2, NULL, 'зачислен'),
(2, 1, 8.0, 'зачислен'),
(3, 2, 7.5, 'зачислен');
```

* `student_id` — студент, который записан. Внешний ключ на `students`.
* `course_id` — курс, на который записан студент. Внешний ключ на `courses`.
* `grade` — оценка (допустимы только значения 0–10). Если курс ещё не завершён, может быть `NULL`.
* `status` — статус зачисления (по умолчанию `'зачислен'`).

# Примеры простых запросов к нашей созданной и наполненной БД

### 1. Все факультеты

```sql
SELECT * 
FROM faculties;
```

---

### 2. Список студентов по алфавиту

```sql
SELECT full_name, birth_date 
FROM students
ORDER BY full_name ASC;
```

---

### 3. Студенты мужского пола

```sql
SELECT full_name, gender 
FROM students
WHERE gender = 'M';
```

---

### 4. Список групп студентов

```sql
SELECT group_name, specialization 
FROM student_groups
ORDER BY group_name;
```

---

### 5. Все курсы типа «Лекция»

```sql
SELECT course_name, course_type 
FROM courses
WHERE course_type = 'Лекция';
```

---

### 6. Преподаватели, устроившиеся после 2016 года

```sql
SELECT full_name, hire_date 
FROM teachers
WHERE hire_date > '2016-01-01';
```

---

### 7. Все оценки студентов (где они уже выставлены)

```sql
SELECT enrollment_id, student_id, grade 
FROM enrollments
WHERE grade IS NOT NULL;
```

---

### 8. Студенты, у которых в телефоне код «7910»

```sql
SELECT full_name, phone 
FROM students
WHERE phone LIKE '7910%';
```

---

### 9. Все преподаватели с указанием должности

```sql
SELECT full_name, position 
FROM teachers;
```

---

### 10. Курсы, которые ещё не закончились

```sql
SELECT course_name, end_date 
FROM courses
WHERE end_date > CURRENT_DATE;
```

---

### 11. Средняя оценка по всем курсам (одной строкой)

```sql
SELECT AVG(grade) AS avg_grade 
FROM enrollments;
```

---

### 12. Максимальная и минимальная оценка

```sql
SELECT MAX(grade) AS max_grade, MIN(grade) AS min_grade
FROM enrollments;
```

---

### 13. Количество студентов в таблице

```sql
SELECT COUNT(*) AS total_students
FROM students;
```

---

### 14. Количество курсов по типам

```sql
SELECT course_type, COUNT(*) AS course_count
FROM courses
GROUP BY course_type;
```

---

### 15. Количество студентов по статусу

```sql
SELECT status, COUNT(*) AS student_count
FROM students
GROUP BY status;
```

---

### 16. Студенты, у которых email оканчивается на `@univ.ru`

```sql
SELECT full_name, email
FROM students
WHERE email LIKE '%@univ.ru';
```

---

### 17. Список преподавателей с сортировкой по должности, а внутри — по имени

```sql
SELECT full_name, position
FROM teachers
ORDER BY position ASC, full_name ASC;
```

---

### 18. Курсы, которые заканчиваются в декабре (по месяцу даты)

```sql
SELECT course_name, end_date
FROM courses
WHERE EXTRACT(MONTH FROM end_date) = 12;
```

---

### 19. Преподаватели, у которых должность не указана как «Доцент»

```sql
SELECT full_name, position
FROM teachers
WHERE position <> 'Доцент';
```

---

### 20. Список студентов, родившихся в 2002 году

```sql
SELECT full_name, birth_date
FROM students
WHERE EXTRACT(YEAR FROM birth_date) = 2002;
```

---

### 21. Количество студентов мужского и женского пола

```sql
SELECT gender, COUNT(*) AS student_count
FROM students
GROUP BY gender;
```

---

### 22. Средний балл студентов со статусом «зачислен»

```sql
SELECT AVG(grade) AS avg_enrolled_grade
FROM enrollments
WHERE status = 'зачислен';
```
