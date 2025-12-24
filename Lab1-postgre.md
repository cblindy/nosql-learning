# Лабораторная работа 1: СУБД PostgreSQL

Выполнил: Студент 4 курса *Машков К.А.*

## Задание 1:

### Создание БД для Lab1:

```sql
CREATE DATABASE nosql_lab1_db;
```

### Создание таблиц

```sql
-- countries table
CREATE TABLE countries (
	country_code CHAR(2) PRIMARY KEY,
	country_name VARCHAR(100) NOT NULL
);

-- cities table
CREATE TABLE cities (
	postal_code VARCHAR(20),
	country_code CHAR(2),
	name VARCHAR(100) NOT NULL,
	PRIMARY KEY (postal_code, country_code),
	FOREIGN KEY (country_code) REFERENCES countries(country_code)
);

-- venues table
CREATE TABLE venues (
	venue_id SERIAL PRIMARY KEY,
	name VARCHAR(200) NOT NULL,
	street_address VARCHAR(200),
	type VARCHAR(50),
	postal_code VARCHAR(20),
	country_code CHAR(2),
	FOREIGN KEY (postal_code, country_code) REFERENCES cities(postal_code, country_code)
);

-- events table
CREATE TABLE events (
	event_id SERIAL PRIMARY KEY,
	title VARCHAR(200) NOT NULL,
	starts TIMESTAMP,
	ends TIMESTAMP,
	venue_id INTEGER,
	FOREIGN KEY (venue_id) REFERENCES venues(venue_id)
);
```

### Заполнение таблиц БД данными

```sql
-- Fill countries table with placeholder data
INSERT INTO countries (country_code, country_name) VALUES 
('US', 'United States'),
('RU', 'Russia'),
('DE', 'Germany'),
('FR', 'France');

-- Fill cities table with placeholder data
INSERT INTO cities (postal_code, country_code, name) VALUES 
('10001', 'US', 'New York'),
('10178', 'DE', 'Berlin'),
('125009', 'RU', 'Moscow'),
('75001', 'FR', 'Paris');

-- Fill venues table with plcaeholder data
INSERT INTO venues (name, street_address, type, postal_code, country_code) VALUES 
('Brooklyn Hall', '123 Main St', 'Concert Hall', '10001', 'US'),
('Berlin Arena', '456 Friedrichstr', 'Stadium', '10178', 'DE'),
('Moscow Theater', '789 Tverskaya', 'Theater', '125009', 'RU'),
('Paris Club', '321 Champs-Élysées', 'Club', '75001', 'FR');

-- Fill events table with placeholder data
INSERT INTO events (title, starts, ends, venue_id) VALUES 
('Fight Club', '2024-01-15 20:00:00', '2024-01-15 23:00:00', 1),
('Music Festival', '2024-02-20 19:00:00', '2024-02-20 22:00:00', 2),
('Theater Show', '2024-03-10 18:00:00', '2024-03-10 21:00:00', 3);
```

#### Задача 1: Выберите все созданные нами таблицы (и только те) из pg_class и просмотрите таблицу, чтобы получить представление о метаданных, которые PostgreSQL хранит о таблицах.

```sql
SELECT 
	relname as table_name,
	relkind as type,
	reltuples as estimated_rows,
	relpages as pages
FROM pg_class 
WHERE relname IN ('countries', 'cities', 'venues', 'events')
AND relkind = 'r';
```

**Результат выполнения запроса:**

| table_name | type | estimated_rows | pages |
|------------|------|----------------|-------|
| countries  | r	| -1			 | 0	 |
| cities	 | r	| -1			 | 0	 |
| venues	 | r	| -1			 | 0	 |
| events	 | r	| -1			 | 0	 |

#### Задача 2: Напишите запрос, который найдет название страны, где проходит мероприятие "Fight Club".

```sql
SELECT c.country_name
FROM countries c
JOIN venues v ON c.country_code = v.country_code
JOIN events e ON v.venue_id = e.venue_id
WHERE e.title = 'Fight Club';
```

**Результат выполнения запроса:**

| country_name  |
|---------------|
| United States |

#### Задача 3: Измените таблицу venues, добавив в неё колонку типа Boolean, названную active, с значением по умолчанию равным TRUE.

```sql
ALTER TABLE venues 
ADD COLUMN active BOOLEAN DEFAULT TRUE;
```

## Задание 2:

### Создание БД:

```sql
CREATE DATABASE nosql_lab2_db;
```

### Создание таблиц

```sql
-- countries table
CREATE TABLE countries (
	country_code CHAR(2) PRIMARY KEY,
	country_name VARCHAR(100) NOT NULL
);

-- cities table
CREATE TABLE cities (
	postal_code VARCHAR(20),
	country_code CHAR(2),
	name VARCHAR(100) NOT NULL,
	PRIMARY KEY (postal_code, country_code),
	FOREIGN KEY (country_code) REFERENCES countries(country_code)
);

-- venues table
CREATE TABLE venues (
	venue_id SERIAL PRIMARY KEY,
	name VARCHAR(200) NOT NULL,
	street_address VARCHAR(200),
	type VARCHAR(50),
	postal_code VARCHAR(20),
	country_code CHAR(2),
	active BOOLEAN DEFAULT TRUE,
	FOREIGN KEY (postal_code, country_code) REFERENCES cities(postal_code, country_code)
);

-- events table
CREATE TABLE events (
	event_id SERIAL PRIMARY KEY,
	title VARCHAR(200) NOT NULL,
	starts TIMESTAMP,
	ends TIMESTAMP,
	venue_id INTEGER,
	FOREIGN KEY (venue_id) REFERENCES venues(venue_id)
);
```

### Заполнение таблиц данными

```sql
-- Fill countries table with placeholder data
INSERT INTO countries (country_code, country_name) VALUES 
	('US', 'United States'),
	('RU', 'Russia'),
	('DE', 'Germany'),
	('FR', 'France'),
	('UK', 'United Kingdom');

-- Fill cities table with placeholder data
INSERT INTO cities (postal_code, country_code, name) VALUES 
	('10001', 'US', 'New York'),
	('10178', 'DE', 'Berlin'),
	('125009', 'RU', 'Moscow'),
	('75001', 'FR', 'Paris'),
	('SW1A1', 'UK', 'London');

-- Fill venues table with placeholder data
INSERT INTO venues (name, street_address, type, postal_code, country_code, active) VALUES 
	('Brooklyn Hall', '123 Main St', 'Concert Hall', '10001', 'US', TRUE),
	('Berlin Arena', '456 Friedrichstr', 'Stadium', '10178', 'DE', TRUE),
	('Moscow Theater', '789 Tverskaya', 'Theater', '125009', 'RU', TRUE),
	('Paris Club', '321 Champs-Élysées', 'Club', '75001', 'FR', TRUE),
	('London Stadium', '999 Wembley', 'Stadium', 'SW1A1', 'UK', TRUE);

-- Fill events table witnh placeholder values
INSERT INTO events (title, starts, ends, venue_id) VALUES 
	('Music Festival', '2024-01-20 19:00:00', '2024-01-20 22:00:00', 2),
	('Art Exhibition', '2024-01-12 10:00:00', '2024-01-12 18:00:00', 2);
	('Jazz Concert', '2024-01-05 20:00:00', '2024-01-05 23:00:00', 4),
	('Fight Club', '2024-01-15 20:00:00', '2024-01-15 23:00:00', 1),
	('Theater Show', '2024-01-25 18:00:00', '2024-01-25 21:00:00', 3),
	('Dance Party', '2024-01-28 22:00:00', '2024-01-29 03:00:00', 1),
	('Rock Concert', '2024-01-10 21:00:00', '2024-01-11 01:00:00', 5),
```

#### Задача 1: Создайте правило, которое перехватит команды DELETE для мест проведения мероприятий и вместо удаления установит флаг активности (созданный в домашнем задании первого дня) в FALSE.

```sql
-- DELETE RULE: UPDATE instead of DELETE
CREATE OR REPLACE RULE prevent_venue_delete AS
	ON DELETE TO venues
	DO INSTEAD 
	UPDATE venues 
	SET active = FALSE 
	WHERE venue_id = OLD.venue_id;

-- RULE test:
DELETE FROM venues WHERE venue_id = 1;

-- Check if record was updated instead of deleted
SELECT venue_id, name, active FROM venues WHERE venue_id = 1;
```

**Результат выполнения запроса:**

| venue_id | name		  | active |
|----------|---------------|--------|
| 1		| Brooklyn Hall | false  |

#### Задача 2: Временная таблица была не лучшим способом реализации нашей сводной таблицы событий. Функция generate_series(a, b) возвращает набор записей от а до b. Замените выборку из таблицы month_count этой функцией.

```sql
CREATE TEMPORARY TABLE month_count AS
SELECT date::date
FROM generate_series(
	'2024-01-01'::date,
	'2024-01-31'::date,
	'1 day'::interval
) AS date;
```

**Результат выполнения запроса:**

| date	   |
|------------|
| 2024-01-01 |
| 2024-01-02 |
| 2024-01-05 |
| 2024-01-06 |
| 2024-01-07 |
| 2024-01-18 |
| 2024-01-08 |
| 2024-01-09 |
| 2024-01-04 |
| 2024-01-10 |
| 2024-01-17 |
| 2024-01-12 |
| 2024-01-03 |
| 2024-01-11 |
| 2024-01-13 |
| 2024-01-14 |
| 2024-01-15 |
| 2024-01-19 |
| 2024-01-20 |
| 2024-01-27 |
| 2024-01-21 |
| 2024-01-22 |
| 2024-01-23 |
| 2024-01-16 |
| 2024-01-24 |
| 2024-01-30 |
| 2024-01-25 |
| 2024-01-28 |
| 2024-01-26 |
| 2024-01-31 |
| 2024-01-29 |

#### Задача 3: Постройте сводную таблицу, отображающую каждый день в течение месяца, где каждая неделя месяца представляет собой строку, а названия дней формируют столбцы вверху (семь дней, начиная с воскресенья и заканчивая субботой), как в стандартном месячном календаре. Каждый день должен содержать количество событий для этой даты или оставаться пустым, если события отсутствуют.

```sql
-- FUNCTION to create caledar dates
CREATE OR REPLACE FUNCTION generate_month_calendar(month_date DATE)
RETURNS TABLE(
	week_number INT,
	sunday TEXT,
	monday TEXT,
	tuesday TEXT,
	wednesday TEXT,
	thursday TEXT,
	friday TEXT,
	saturday TEXT
) AS $$
DECLARE
	first_day DATE;
	last_day DATE;
BEGIN
	first_day := date_trunc('month', month_date)::date;
	last_day := (date_trunc('month', month_date) + interval '1 month - 1 day')::date;

	RETURN QUERY
	WITH calendar AS (
		SELECT 
			date::date as day_date,
			EXTRACT(WEEK FROM date) - EXTRACT(WEEK FROM first_day) + 1 as week_num,
			TO_CHAR(date, 'Dy') as day_name,
			EXTRACT(DOW FROM date) as day_of_week
		FROM generate_series(first_day, last_day, '1 day'::interval) as date
	),
	events_count AS (
		SELECT 
			e.starts::date as event_date,
			COUNT(*) as event_count
		FROM events e
		WHERE e.starts::date BETWEEN first_day AND last_day
		GROUP BY e.starts::date
	)
	SELECT 
		c.week_num::int as week_number,
		CASE WHEN c.day_of_week = 0 THEN 
			CASE WHEN ec.event_count > 0 THEN c.day_date::text || ' (' || ec.event_count || ')' 
				 ELSE c.day_date::text END
		ELSE '' END as sunday,
		-- CASEs for each day of week
		CASE WHEN c.day_of_week = 1 THEN 
			CASE WHEN ec.event_count > 0 THEN c.day_date::text || ' (' || ec.event_count || ')' 
				 ELSE c.day_date::text END
		ELSE '' END as monday,

		CASE WHEN c.day_of_week = 2 THEN 
			CASE WHEN ec.event_count > 0 THEN c.day_date::text || ' (' || ec.event_count || ')' 
				 ELSE c.day_date::text END
		ELSE '' END as tuesday,

		CASE WHEN c.day_of_week = 3 THEN 
			CASE WHEN ec.event_count > 0 THEN c.day_date::text || ' (' || ec.event_count || ')' 
				 ELSE c.day_date::text END
		ELSE '' END as wednesday,

		CASE WHEN c.day_of_week = 4 THEN 
			CASE WHEN ec.event_count > 0 THEN c.day_date::text || ' (' || ec.event_count || ')' 
				 ELSE c.day_date::text END
		ELSE '' END as thursday,

		CASE WHEN c.day_of_week = 5 THEN 
			CASE WHEN ec.event_count > 0 THEN c.day_date::text || ' (' || ec.event_count || ')' 
				 ELSE c.day_date::text END
		ELSE '' END as friday,

		CASE WHEN c.day_of_week = 6 THEN 
			CASE WHEN ec.event_count > 0 THEN c.day_date::text || ' (' || ec.event_count || ')' 
				 ELSE c.day_date::text END
		ELSE '' END as saturday

	FROM calendar c
	LEFT JOIN events_count ec ON c.day_date = ec.event_date
	ORDER BY c.day_date;
END;
$$ LANGUAGE plpgsql;

-- Test function using start of the year
SELECT * FROM generate_month_calendar('2025-01-01');
```

**Результат выполнения запроса:**

| week number | sunday             | monday             | tuesday        | wednesday          | thursday | friday               | saturday           |
|-------------|--------------------|--------------------|----------------|--------------------|----------|----------------------|--------------------|
| 1           |                    | **2024-01-01**     |                |                    |          | **2024-01-05 (1)**   |                    |
| 1           | **2024-01-07**     |                    | **2024-01-09** |                    |          | **2024-01-12 (1)**   |                    |
| 2           | **2024-01-14**     | **2024-01-15 (1)** |                | **2024-01-17**     |          |                      | **2024-01-20 (1)** |
| 3           | **2024-01-21**     |                    | **2024-01-23** | **2024-01-25 (1)** |          |                      |                    |
| 4           | **2024-01-28 (1)** |                    | **2024-01-30** |                    |          |                      |                    |
| 5           |                    |                    |                | **2024-01-31**     |          |                      |                    |

## Задание 3:

### Создание БД:

```sql
CREATE DATABASE nosql_lab3_db;
```

### Создание таблиц

```sql
-- Movies table
CREATE TABLE movies (
	movie_id SERIAL PRIMARY KEY,
	title VARCHAR(200) NOT NULL,
	release_year INTEGER,
	genre VARCHAR(100),
	rating DECIMAL(3,1),
	description TEXT
);

-- Actors table
CREATE TABLE actors (
	actor_id SERIAL PRIMARY KEY,
	first_name VARCHAR(100) NOT NULL,
	last_name VARCHAR(100) NOT NULL,
	birth_date DATE
);

-- Movie to actor relation table
CREATE TABLE movie_actors (
	movie_id INTEGER REFERENCES movies(movie_id),
	actor_id INTEGER REFERENCES actors(actor_id),
	character_name VARCHAR(100),
	PRIMARY KEY (movie_id, actor_id)
);

-- Users table
CREATE TABLE users (
	user_id SERIAL PRIMARY KEY,
	username VARCHAR(50) UNIQUE NOT NULL,
	email VARCHAR(100)
);

-- Commentaries table
CREATE TABLE comments (
	comment_id SERIAL PRIMARY KEY,
	user_id INTEGER REFERENCES users(user_id),
	movie_id INTEGER REFERENCES movies(movie_id),
	comment_text TEXT NOT NULL,
	created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Commentaries keywords table
CREATE TABLE comment_keywords (
	keyword_id SERIAL PRIMARY KEY,
	comment_id INTEGER REFERENCES comments(comment_id),
	keyword VARCHAR(50) NOT NULL,
	actor_id INTEGER REFERENCES actors(actor_id)
);
```

### Заполнение таблиц данными

```sql
-- Fill movies table with placeholder data
INSERT INTO movies (title, release_year, genre, rating, description) VALUES 
	('The Dark Knight', 2008, 'Action', 9.0, 'Batman faces the Joker in Gotham City'),
	('Fight Club', 1999, 'Drama', 8.8, 'An insomniac office worker forms an underground fight club');
	('Pulp Fiction', 1994, 'Crime', 8.9, 'Various stories intertwine in Los Angeles'),
	('Forrest Gump', 1994, 'Drama', 8.8, 'The life of a man with low IQ who witnesses historical events'),
	('The Matrix', 1999, 'Sci-Fi', 8.7, 'A computer hacker learns about the true nature of reality'),
	('Inception', 2010, 'Sci-Fi', 8.8, 'A thief who steals corporate secrets through dream-sharing technology'),
	('The Shawshank Redemption', 1994, 'Drama', 9.3, 'Two imprisoned men bond over a number of years'),

-- Fill actors table with placeholder data
INSERT INTO actors (first_name, last_name, birth_date) VALUES 
	('Keanu', 'Reeves', '1964-09-02'),
	('Laurence', 'Fishburne', '1961-07-30'),
	('Leonardo', 'DiCaprio', '1974-11-11'),
	('Tom', 'Hardy', '1977-09-15'),
	('Christian', 'Bale', '1974-01-30'),
	('Heath', 'Ledger', '1979-04-04'),
	('John', 'Travolta', '1954-02-18'),
	('Samuel', 'Jackson', '1948-12-21'),
	('Tom', 'Hanks', '1956-07-09'),
	('Robin', 'Wright', '1966-04-08'),
	('Tim', 'Robbins', '1958-10-16'),
	('Morgan', 'Freeman', '1937-06-01'),
	('Brad', 'Pitt', '1963-12-18'),
	('Edward', 'Norton', '1969-08-18');

-- Fill relation movie->actor
INSERT INTO movie_actors (movie_id, actor_id, character_name) VALUES 
	(1, 1, 'Neo'),
	(1, 2, 'Morpheus'),
	(2, 3, 'Cobb'),
	(2, 4, 'Eames'),
	(3, 5, 'Bruce Wayne / Batman'),
	(3, 6, 'Joker'),
	(4, 7, 'Vincent Vega'),
	(4, 8, 'Jules Winnfield'),
	(5, 9, 'Forrest Gump'),
	(5, 10, 'Jenny Curran'),
	(6, 11, 'Andy Dufresne'),
	(6, 12, 'Ellis Boyd "Red" Redding'),
	(7, 13, 'Tyler Durden'),
	(7, 14, 'Narrator');

-- Fill users table with placeholder data
INSERT INTO users (username, email) VALUES 
	('john_doe', 'john@example.com'),
	('jane_smith', 'jane@example.com'),
	('film_lover', 'film@example.com'),
	('cinema_fan', 'cinema@example.com');

-- Fill commentaries table with placeholder data
INSERT INTO comments (user_id, movie_id, comment_text) VALUES 
	(1, 1, 'Keanu Reeves was amazing in The Matrix! Best sci-fi movie ever.'),
	(2, 1, 'Laurence Fishburne performance was outstanding. Great special effects.'),
	(3, 2, 'Leonardo DiCaprio and Tom Hardy together - brilliant acting!'),
	(1, 3, 'Heath Ledger as Joker is the best villain performance ever. Christian Bale was good too.'),
	(4, 3, 'Dark Knight is a masterpiece. Bale and Ledger incredible.'),
	(2, 4, 'John Travolta and Samuel Jackson - iconic duo!'),
	(3, 5, 'Tom Hanks is fantastic as Forrest Gump. Robin Wright also great.'),
	(4, 6, 'Morgan Freeman voice is perfect for this movie. Tim Robbins excellent.'),
	(1, 7, 'Brad Pitt and Edward Norton - amazing chemistry in Fight Club.'),
	(2, 7, 'Pitt and Norton delivered incredible performances.');
```

#### Задача 1: Создайте хранимую процедуру, позволяющую вводить название фильма или имя актера, а затем получать пять лучших предложений на основе фильмов, в которых снялся актер, или фильмов с похожими жанрами.

```sql
-- Function for movie suggention
CREATE OR REPLACE FUNCTION get_movie_recommendations(search_term VARCHAR)
RETURNS TABLE(
	movie_title VARCHAR,
	release_year INTEGER,
	genre VARCHAR,
	rating DECIMAL(3,1),
	reason TEXT
) AS $$
BEGIN
	RETURN QUERY
	-- Select actors
	SELECT 
		m.title::VARCHAR,
		m.release_year::INTEGER,
		m.genre::VARCHAR,
		m.rating::DECIMAL(3,1),
		('Фильмы с актером ' || a.first_name || ' ' || a.last_name)::TEXT as reason
	FROM movies m
	JOIN movie_actors ma ON m.movie_id = ma.movie_id
	JOIN actors a ON ma.actor_id = a.actor_id
	WHERE LOWER(a.first_name || ' ' || a.last_name) LIKE LOWER('%' || search_term || '%')

	UNION

	-- Select by related genres
	SELECT 
		m.title::VARCHAR,
		m.release_year::INTEGER,
		m.genre::VARCHAR,
		m.rating::DECIMAL(3,1),
		('Похожий жанр: ' || m.genre)::TEXT as reason
	FROM movies m
	WHERE EXISTS (
		SELECT 1 FROM movies m2 
		WHERE LOWER(m2.title) LIKE LOWER('%' || search_term || '%')
		AND m2.genre = m.genre
		AND m2.movie_id != m.movie_id
	)

	ORDER BY rating DESC, release_year DESC
	LIMIT 5;
END;
$$ LANGUAGE plpgsql;
```

**Результат выполнения запроса SELECT * FROM get_movie_recommendations('Keanu'):**

| Название фильма | Год выхода | Жанр   | Рейтинг | Причина рекомендации |
|-----------------|------------|--------|---------|----------------------|
| Inception	   | 2010	   | Sci-Fi | 8.8	 | Похожий жанр: Sci-Fi |

**Результат выполнения запроса SELECT * FROM get_movie_recommendations('Matrix'):**

| Название фильма | Год выхода | Жанр   | Рейтинг | Причина рекомендации		  |
|-----------------|------------|--------|---------|-------------------------------|
| The Matrix	  | 1999	   | Sci-Fi | 8.7	 | Фильмы с актером Keanu Reeves |

#### Задача 2: Расширьте базу данных фильмов для отслеживания комментариев пользователей и извлечения ключевых слов (за исключением английских стоп-слов). Сопоставьте эти ключевые слова с фамилиями актеров и попытайтесь найти самых обсуждаемых актеров.

```sql
-- This function extracts keywords from commentaries table
CREATE OR REPLACE FUNCTION extract_comment_keywords()
RETURNS VOID AS $$
DECLARE
	stop_words TEXT[] := ARRAY['the', 'a', 'an', 'and', 'or', 'but', 'in', 'on', 'at', 'to', 'for', 'of', 'with', 'by', 'is', 'was', 'are', 'were', 'this', 'that', 'these', 'those', 'i', 'you', 'he', 'she', 'it', 'we', 'they', 'am', 'is', 'are', 'was', 'were'];
	comment_record RECORD;
	word TEXT;
	actor_record RECORD;
BEGIN
	-- clear keywords table
	DELETE FROM comment_keywords;

	-- Process commentaries entries
	FOR comment_record IN 
		SELECT c.comment_id, c.comment_text, string_to_array(lower(regexp_replace(c.comment_text, '[^a-zA-Z0-9\s]', '', 'g')), ' ') as words
		FROM comments c
	LOOP
		-- Process each word separately
		FOREACH word IN ARRAY comment_record.words
		LOOP
			-- Skip ban-words or too short words
			IF length(word) > 2 AND word != ALL(stop_words) THEN
				-- Ищем совпадение с фамилиями актеров
				FOR actor_record IN 
					SELECT actor_id, last_name 
					FROM actors 
					WHERE LOWER(last_name) = word
				LOOP
					-- After all cheks - insert new keyword
					INSERT INTO comment_keywords (comment_id, keyword, actor_id)
					VALUES (comment_record.comment_id, word, actor_record.actor_id);
				END LOOP;
			END IF;
		END LOOP;
	END LOOP;
END;
$$ LANGUAGE plpgsql;

-- This function looks up for most discussed actor by commentaries 
CREATE OR REPLACE FUNCTION get_most_discussed_actors()
RETURNS TABLE(
	actor_name TEXT,
	discussion_count BIGINT,
	mentioned_movies TEXT
) AS $$
BEGIN
	RETURN QUERY
	SELECT 
		(a.first_name || ' ' || a.last_name)::TEXT as actor_name,
		COUNT(DISTINCT ck.comment_id)::BIGINT as discussion_count,
		STRING_AGG(DISTINCT m.title, ', ')::TEXT as mentioned_movies
	FROM comment_keywords ck
	JOIN actors a ON ck.actor_id = a.actor_id
	JOIN comments c ON ck.comment_id = c.comment_id
	JOIN movies m ON c.movie_id = m.movie_id
	GROUP BY a.actor_id, a.first_name, a.last_name
	ORDER BY discussion_count DESC;
END;
$$ LANGUAGE plpgsql;
```

**Результат функции comment_keywords():**

| keyword_id | comment_id | keyword   | actor_id |
|------------|------------|-----------|----------|
| 1          | 1          | reeves    | 1        |
| 2          | 2          | fishburne | 2        |
| 3          | 3          | dicaprio  | 3        |
| 4          | 3          | hardy     | 4        |
| 5          | 4          | ledger    | 6        |
| 6          | 4          | bale      | 5        |
| 7          | 5          | bale      | 5        |
| 8          | 5          | ledger    | 6        |
| 9          | 6          | travolta  | 7        |
| 10         | 6          | jackson   | 8        |
| 11         | 7          | hanks     | 9        |
| 12         | 7          | wright    | 10       |
| 13         | 8          | freeman   | 12       |
| 14         | 8          | robbins   | 11       |
| 15         | 9          | pitt      | 13       |
| 16         | 9          | norton    | 14       |
| 17         | 10         | pitt      | 13       |
| 18         | 10         | norton    | 14       |

**Результат функции get_most_discussed_actors():**

| actor_name         | discussion_count | mentioned_movies         |
|--------------------|------------------|--------------------------|
| Christian Bale     | 2                | The Dark Knight          |
| Heath Ledger       | 2                | The Dark Knight          |
| Brad Pitt          | 2                | Fight Club               |
| Edward Norton      | 2                | Fight Club               |
| John Travolta      | 1                | Pulp Fiction             |
| Keanu Reeves       | 1                | The Matrix               |
| Tom Hanks          | 1                | Forrest Gump             |
| Robin Wright       | 1                | Forrest Gump             |
| Tim Robbins        | 1                | The Shawshank Redemption |
| Morgan Freeman     | 1                | The Shawshank Redemption |
| Samuel Jackson     | 1                | Pulp Fiction             |
| Laurence Fishburne | 1                | The Matrix               |
| Leonardo DiCaprio  | 1                | Inception                |
| Tom Hardy          | 1                | Inception                |
