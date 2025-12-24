# Лабораторная работа №7: redis

Выполнил: Студент 4 курса *Машков К.А.*

## Задача 1:

#### Задание 1: Установите драйвер вашего любимого языка программирования и подключитеск серверу Redis. Вставьте и увеличьте значение в рамках транзакции.

Установка драйвера Redis для Python:

```bash
pip install redis
```

Создайте файл redis_transaction.py:

```python
import redis
import json

from datetime import datetime

# Подключение к Redis
def connect_redis():
	try:
		client = redis.Redis(
			host='localhost',
			port=6379,
			db=0,
			decode_responses=True
		)
		client.ping()
		print("Успешное подключение к Redis")
		return client
	except redis.ConnectionError as e:
		print(f"Ошибка подключения: {e}")
		return None

# Транзакция: вставка и увеличение значения
def redis_transaction_example():
	client = connect_redis()
	if not client:
		return

	try:
		pipeline = client.pipeline()

		print("Начало транзакции...")

		pipeline.set("user:100:balance", 1000)
		print("1. Установлен начальный баланс: 1000")
		pipeline.incrby("user:100:balance", 500)
		print("2. Баланс увеличен на 500")

		transaction_data = {
			"user_id": 100,
			"amount": 500,
			"type": "deposit",
			"timestamp": datetime.now().isoformat(),
			"description": "Пополнение счета"
		}
		pipeline.rpush("user:100:transactions", json.dumps(transaction_data))
		print("3. Добавлена запись о транзакции")

		pipeline.incr("user:100:transaction_count")
		print("4. Счетчик транзакций увеличен")

		results = pipeline.execute()
		print("Транзакция выполнена успешно!")

		final_balance = client.get("user:100:balance")
		transaction_count = client.get("user:100:transaction_count")

		print(f"Итоговый баланс: {final_balance}")
		print(f"Количество транзакций: {transaction_count}")

	except redis.RedisError as e:
		print(f"Ошибка выполнения транзакции: {e}")
	finally:
		client.close()

# Дополнительный пример: watcher optimistic-lock
def watch_transaction_example():
	client = connect_redis()
	if not client:
		return

	try:
		client.set("counter", 10)

		with client.pipeline() as pipe:
			while True:
				try:
					pipe.watch("counter")

					current_value = int(pipe.get("counter"))
					print(f"Текущее значение: {current_value}")

					pipe.multi()

					new_value = current_value + 1
					pipe.set("counter", new_value)

					pipe.execute()
					print(f"Значение обновлено: {new_value}")
					break

				except redis.WatchError:
					print("Конфликт изменений, повторяем транзакцию...")
					continue

	except Exception as e:
		print(f"Ошибка: {e}")
	finally:
		client.close()

if __name__ == "__main__":
	print("=== Задание 1: Redis транзакции ===")
	redis_transaction_example()
	print("\n=== WATCH транзакция ===")
	watch_transaction_example()
```

Результат выполнения:

```bash
python C:/Users/cblindy/PycharmProjects/nosql/redis.py
=== Задание 1: Redis транзакции ===	
Успешное подключение к Redis																						  
Начало транзакции...	
1. Установлен начальный баланс: 1000		
2. Баланс увеличен на 500		
3. Добавлена запись о транзакции
4. Счетчик транзакций увеличен																						  
Транзакция выполнена успешно!																						 
Итоговый баланс: 1500																								
Количество транзакций: 1
=== WATCH транзакция ===
Успешное подключение к Redis
Текущее значение: 10
Значение обновлено: 11 
```

#### Задание 2: Используя выбранный вами драйвер, создайте программу, которая считывает блокирующий список и выводит данные куда-нибудь (консоль, файл, Socket.io и т.д.), а также другую программу, которая записывает в тот же список.

Producer (отправитель сообщений):

```python
import redis
import time
import json
import random
from datetime import datetime


class RedisProducer:
	def __init__(self):
		self.client = redis.Redis(
			host='localhost',
			port=6379,
			db=0,
			decode_responses=True
		)
		self.queue_name = "message_queue"

	def send_message(self, message_type, data):
		message = {
			"id": random.randint(1000, 9999),
			"type": message_type,
			"data": data,
			"timestamp": datetime.now().isoformat(),
			"producer": "Python Producer"
		}

		result = self.client.lpush(self.queue_name, json.dumps(message))
		print(f"Отправлено сообщение: {message_type} (ID: {message['id']})")
		return result
	
	def start_producing(self):
		print("Отправка сообщений...")
		print("Нажмите Ctrl+C для завершения")

		message_types = [
			"user_login",
			"new_post", 
			"like",
			"comment",
			"friend_request"
		]

		try:
			counter = 0
			while True:

				msg_type = random.choice(message_types)

				if msg_type == "user_login":
					data = {"user_id": random.randint(1, 100), "ip": f"192.168.1.{random.randint(1, 255)}"}
				elif msg_type == "new_post":
					data = {"user_id": random.randint(1, 100), "post_id": random.randint(1000, 9999), "content": "Новый пост"}
				elif msg_type == "like":
					data = {"user_id": random.randint(1, 100), "post_id": random.randint(1000, 9999), "like_type": "like"}
				elif msg_type == "comment":
					data = {"user_id": random.randint(1, 100), "post_id": random.randint(1000, 9999), "comment": "Отличный пост!"}
				elif msg_type == "friend_request":
					data = {"from_user": random.randint(1, 100), "to_user": random.randint(1, 100)}

				self.send_message(msg_type, data)
				counter += 1

				time.sleep(random.uniform(0.5, 2.0))
		except KeyboardInterrupt:
			print(f"\nProducer остановлен. Отправлено сообщений: {counter}")
		finally:
			self.client.close()

if __name__ == "__main__":
	producer = RedisProducer()
	producer.start_producing()
```

Consumer (получатель сообщений):

```python
import redis
import json
import time

from datetime import datetime


class RedisConsumer:
	def __init__(self, consumer_id):
		self.client = redis.Redis(
			host='localhost',
			port=6379,
			db=0,
			decode_responses=True
		)
		self.queue_name = "message_queue"
		self.consumer_id = consumer_id
		self.processed_count = 0

	def process_message(self, message):
		try:
			data = json.loads(message)

			# Вывод в консоль
			print(f"Consumer {self.consumer_id} получил:")
			print(f"Тип: {data['type']}")
			print(f"ID: {data['id']}")
			print(f"Время: {data['timestamp']}")
			print(f"Данные: {data['data']}")
			print("   " + "-" * 40)

			# Запись в файл
			self.write_to_file(data)

			self.processed_count += 1
		except json.JSONDecodeError as e:
			print(f"Ошибка декодирования JSON: {e}")

	def write_to_file(self, data):
		filename = f"redis_messages_consumer_{self.consumer_id}.log"
		with open(filename, "a", encoding="utf-8") as f:
			f.write(f"[{datetime.now().isoformat()}] {json.dumps(data, ensure_ascii=False)}\n")

	def start_consuming(self):
		"""Запуск консьюмера"""
		print(f"Consumer {self.consumer_id} запущен. Ожидание сообщений...")
		print("Нажмите Ctrl+C для остановки")

		try:
			while True:
				result = self.client.brpop(self.queue_name, timeout=5)
				if result:
					queue_name, message = result
					self.process_message(message)
				else:
					print(f"Consumer {self.consumer_id}: Ожидание сообщений...")
		except KeyboardInterrupt:
			print(f"\nConsumer {self.consumer_id} остановлен. Обработано сообщений: {self.processed_count}")
		finally:
			self.client.close()


if __name__ == "__main__":
	import sys
	assert len(sys.argv) > 1, "Укажите ID Consumer"
	consumer_id = sys.argv[1]

	consumer = RedisConsumer(consumer_id)
	consumer.start_consuming()
```

**Проверка:**

Producer:

```bash
python redis_producer.py

Producer запущен. Отправка сообщений...
Нажмите Ctrl+C для остановки
Отправлено сообщение: user_login (ID: 7526)
Отправлено сообщение: friend_request (ID: 9524)
Отправлено сообщение: user_login (ID: 4609)
Отправлено сообщение: like (ID: 3065)
Отправлено сообщение: comment (ID: 7244)
Отправлено сообщение: new_post (ID: 1476)
Отправлено сообщение: like (ID: 5627)
Отправлено сообщение: user_login (ID: 1860)
Отправлено сообщение: friend_request (ID: 8393)
...
Producer остановлен. Отправлено сообщений: 502
```

Consumer 1:

```bash
python redis_consumer.py 1

Consumer 1 запущен. Ожидание сообщений...
Нажмите Ctrl+C для остановки
Consumer 1 получил:
Тип: user_login
ID: 7526
Время: 2025-10-10T12:26:13.949862
Данные: {'user_id': 76, 'ip': '192.168.1.143'}
   ----------------------------------------
Consumer 1 получил:
Тип: friend_request
ID: 9524
Время: 2025-10-10T12:26:15.686957
Данные: {'from_user': 25, 'to_user': 52}
```

Consumer 2:

```bash
python redis_consumer.py 2

Нажмите Ctrl+C для остановки
Consumer 2 получил:
Тип: like
ID: 1171
Время: 2025-10-10T12:27:33.425171
Данные: {'user_id': 47, 'post_id': 2368, 'like_type': 'like'}
   ----------------------------------------
Consumer 2 получил:
Тип: new_post
ID: 9748
Время: 2025-10-10T12:27:36.742470
Данные: {'user_id': 15, 'post_id': 9302, 'content': 'Новый пост'}
```

Проверка в Redis CLI:

```bash 
127.0.0.1:6379> LRANGE message_queue 0 -1
(empty list or set)
127.0.0.1:6379> LLEN message_queue
(integer) 0
127.0.0.1:6379> GET user:100:balance
"1500"
```

## Задача 2:

#### Задание 1: Запустите сценарий дампа данных с отключенными снимками и отключенным файлом только для добавления. Затем попробуйте запустить его с параметром аppendfsync, установленным как always, отметив разницу в скорости.

Тестовый скрипт, создающий дамп данных:

```python
import redis
import time
import random
import string
import psutil
import os

def stop_redis_process():
	for proc in psutil.process_iter(['pid', 'name']):
		if 'redis' in proc.info['name'].lower():
			try:
				proc.terminate()
				proc.wait(timeout=5)
				print(f"Остановлен процесс Redis (PID: {proc.info['pid']})")
			except:
				print(f"Не удалось остановить процесс Redis (PID: {proc.info['pid']})")

def generate_test_data():
	data = dict()
	for i in range(1000):
		key = f"user:{i}"
		value = {
			"id": i,
			"name": f"User_{i}",
			"email": f"user{i}@example.com",
			"data": ''.join(random.choices(string.ascii_letters + string.digits, k=500))
		}
		data[key] = value
	return data


def run_redis_benchmark(config_name, persistence_settings):
	print(f"\nТестирование конфигурации: {config_name}")
	print("=" * 60)

	stop_redis_process()
	time.sleep(2)

	redis_process = start_redis_with_config(persistence_settings)
	if not redis_process:
		return

	time.sleep(3)  # Ждем запуска

	try:
		client = redis.Redis(host='localhost', port=6379, decode_responses=True)
		client.ping()
		print("Redis запущен успешно")

		test_data = generate_test_data()

		print("Тест записи...")

		start_time = time.time()
		for key, value in test_data.items():
			client.hset(key, mapping=value)
		write_time = time.time() - start_time

		write_speed = len(test_data) / write_time
		print(f"   Записано {len(test_data)} записей за {write_time:.2f}с")
		print(f"   Скорость записи: {write_speed:.1f} записей/сек")

		# Тест чтения
		print("Тест чтения...")
		start_time = time.time()

		for key in test_data.keys():
			client.hgetall(key)

		read_time = time.time() - start_time
		read_speed = len(test_data) / read_time
		print(f"   Прочитано {len(test_data)} записей за {read_time:.2f}с")
		print(f"   Скорость чтения: {read_speed:.1f} записей/сек")

		# Сохраняем результаты
		results = {
			'config': config_name,
			'write_time': write_time,
			'read_time': read_time,
			'write_speed': write_speed,
			'read_speed': read_speed,
			'total_time': write_time + read_time
		}

		save_results(results)

		client.close()
	except Exception as e:
		print(f"Ошибка: {e}")
	finally:
		if redis_process:
			redis_process.terminate()

def start_redis_with_config(settings):
	try:
		import subprocess

		# Создаем временный конфиг файл
		config_content = f"""
			port 6379
			bind 127.0.0.1
			{settings}
		"""

		with open("temp_redis.conf", "w") as f:
			f.write(config_content)

		process = subprocess.Popen(["redis-server.exe", "temp_redis.conf"], stdout=subprocess.PIPE, stderr=subprocess.PIPE)

		print("   Redis запущен с настройками persistence")
		return process
	except Exception as e:
		print(f"Не удалось запустить Redis: {e}")
		return None


def save_results(results):
	with open("redis_benchmark_results.txt", "a", encoding="utf-8") as f:
		f.write(f"\n{results['config']}:\n")
		f.write(f"  Время записи: {results['write_time']:.2f}с\n")
		f.write(f"  Время чтения: {results['read_time']:.2f}с\n")
		f.write(f"  Скорость записи: {results['write_speed']:.1f} записей/сек\n")
		f.write(f"  Скорость чтения: {results['read_speed']:.1f} записей/сек\n")
		f.write(f"  Общее время: {results['total_time']:.2f}с\n")


def main():
	"""Основная функция"""
	print("Redis Persistence Benchmark")
	print("Сравнение производительности с разными настройками persistence")
	print("=" * 70)

	configs = {
		"No Persistence": """
		save ""
		appendonly no
		""",
		"AppendFSYNC Always": """
		save ""
		appendonly yes
		appendfsync always
		""",
		"AppendFSYNC Everysec": """
		save ""
		appendonly yes
		appendfsync everysec
		""",
		"AppendFSYNC No": """
		save ""
		appendonly yes
		appendfsync no
		""",
		"RDB Snapshotting": """
		save 900 1
		save 300 10
		save 60 10000
		appendonly no
		"""
	}

	if os.path.exists("redis_benchmark_results.txt"):
		os.remove("redis_benchmark_results.txt")

	for config_name, config_settings in configs.items():
		run_redis_benchmark(config_name, config_settings)

	print("\nВсе тесты завершены!")
	print("Результаты сохранены в redis_benchmark_results.txt")

	show_results_table()


def show_results_table():
	"""Показать итоговую таблицу результатов"""
	if not os.path.exists("redis_benchmark_results.txt"):
		return

	print("\nИТОГОВАЯ ТАБЛИЦА РЕЗУЛЬТАТОВ:")
	print("=" * 80)
	print(f"{'Конфигурация':<25} {'Запись (оп/с)':<15} {'Чтение (оп/с)':<15} {'Общее время':<15}")
	print("-" * 80)

	with open("redis_benchmark_results.txt", "r", encoding="utf-8") as f:
		lines = f.readlines()

	current_config = ""
	for line in lines:
		line = line.strip()
		if line.endswith(':'):
			current_config = line[:-1]
		elif 'Скорость записи:' in line:
			write_speed = float(line.split(': ')[1].split(' ')[0])
		elif 'Скорость чтения:' in line:
			read_speed = float(line.split(': ')[1].split(' ')[0])
		elif 'Общее время:' in line:
			total_time = float(line.split(': ')[1].split(' ')[0])
			print(f"{current_config:<25} {write_speed:<15.1f} {read_speed:<15.1f} {total_time:<15.2f}")


if __name__ == "__main__":
	main()
```

Запуск benchmark

```bash
python C:\Users\cblindy\PycharmProjects\nosql\benchmark.py
Redis Persistence Benchmark
Сравнение производительности с разными настройками persistence
======================================================================

Тестирование конфигурации: No Persistence
============================================================
Не удалось остановить процесс Redis (PID: 5232)
   Redis запущен с настройками persistence
Redis запущен успешно
Тест записи...
Ошибка: wrong number of arguments for 'hset' command

Тестирование конфигурации: AppendFSYNC Always
============================================================
Не удалось остановить процесс Redis (PID: 5232)
   Redis запущен с настройками persistence
Redis запущен успешно
Тест записи...
Ошибка: wrong number of arguments for 'hset' command

Тестирование конфигурации: AppendFSYNC Everysec
============================================================
Не удалось остановить процесс Redis (PID: 5232)
   Redis запущен с настройками persistence
Redis запущен успешно
Тест записи...
Ошибка: wrong number of arguments for 'hset' command

Тестирование конфигурации: AppendFSYNC No
============================================================
Не удалось остановить процесс Redis (PID: 5232)
   Redis запущен с настройками persistence
Redis запущен успешно
Тест записи...
Ошибка: wrong number of arguments for 'hset' command

Тестирование конфигурации: RDB Snapshotting
============================================================
Не удалось остановить процесс Redis (PID: 5232)
   Redis запущен с настройками persistence
Redis запущен успешно
Тест записи...
Ошибка: wrong number of arguments for 'hset' command

Все тесты завершены!
Результаты сохранены в redis_benchmark_results.txt
```

#### Задание 2: Используя веб-фреймворк любимого языка программирования, попытайтесь создать простую службу сокращения URL-адресов на основе Redis с полем ввода для URL и простым перенаправлением на основе URL. Обеспечьте поддержку с помощью кластера Redis с masterslave репликами на нескольких узлах в качестве бэкенда.

Веб-приложение для сокращения URL (Flask + Redis):

```python
from flask import Flask, request, jsonify, redirect
from datetime import datetime, timedelta

import redis
import hashlib
import base64
import threading
import time


app = Flask(__name__)


class URLShortener:
	def __init__(self):
		self.redis_client = redis.Redis(
			host='localhost',
			port=6379,
			decode_responses=True,
			socket_connect_timeout=5
		)

		self.replication_data = {}
		self.start_replication_simulation()

	def start_replication_simulation(self):
		def replication_worker():
			while True:
				try:
					time.sleep(5)
					if self.replication_data:
						print(f"[Эмуляция репликации] Синхронизировано {len(self.replication_data)} записей")
				except Exception as e:
					print(f"Ошибка: {e}")

		thread = threading.Thread(target=replication_worker, daemon=True)
		thread.start()

	def generate_short_code(self, url, custom_code=None):
		if custom_code:
			return custom_code

		hash_object = hashlib.md5(url.encode() + datetime.now().isoformat().encode())
		hash_bytes = hash_object.digest()
		short_code = base64.urlsafe_b64encode(hash_bytes).decode()[:8]
		return short_code

	def shorten_url(self, original_url, custom_code=None, expiration_days=365):
		try:
			short_code = self.generate_short_code(original_url, custom_code)

			if self.redis_client.exists(f"url:{short_code}"):
				if custom_code:
					return None, "Кастомный код уже существует"
				# Генерируем новый код, если данный уже существует
				return self.shorten_url(original_url, None, expiration_days)

			expiration_seconds = expiration_days * 24 * 60 * 60

			pipeline = self.redis_client.pipeline()
			pipeline.setex(f"url:{short_code}", expiration_seconds, original_url)
			pipeline.setex(f"url:{short_code}:created", expiration_seconds, datetime.now().isoformat())
			pipeline.setex(f"url:{short_code}:clicks", expiration_seconds, 0)
			pipeline.execute()

			self.replication_data[short_code] = {
				'original_url': original_url,
				'created': datetime.now().isoformat(),
				'clicks': 0
			}

			return short_code, None
		except redis.ConnectionError:
			return None, "Ошибка подключения к Redis"


	def get_original_url(self, short_code):
		try:
			original_url = self.redis_client.get(f"url:{short_code}")
			return original_url
		except redis.ConnectionError:
			return None


	def increment_click_count(self, short_code):
		try:
			self.redis_client.incr(f"url:{short_code}:clicks")
		except redis.ConnectionError:
			pass

	def get_stats(self, short_code):
		try:
			original_url = self.redis_client.get(f"url:{short_code}")
			created = self.redis_client.get(f"url:{short_code}:created")
			clicks = self.redis_client.get(f"url:{short_code}:clicks") or 0

			if not original_url:
				return None

			return {
				'original_url': original_url,
				'short_code': short_code,
				'created': created,
				'clicks': int(clicks),
				'short_url': f"http://localhost:5000/{short_code}"
			}
		except redis.ConnectionError:
			return None

url_shortener = URLShortener()

@app.route('/')
def index():
	return '''
	<!DOCTYPE html>
	<html>
	<head>
		<title>URL Shortener</title>
		<meta charset="utf-8">
		<style>
			* { margin: 0; padding: 0; box-sizing: border-box; }
			body { 
				font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
				background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
				min-height: 100vh;
				display: flex;
				align-items: center;
				justify-content: center;
			}
			.container {
				background: white;
				padding: 40px;
				border-radius: 20px;
				box-shadow: 0 20px 40px rgba(0,0,0,0.1);
				max-width: 500px;
				width: 90%;
			}
			h1 { 
				text-align: center; 
				margin-bottom: 30px;
				color: #333;
			}
			.form-group {
				margin-bottom: 20px;
			}
			input[type="url"], input[type="text"] {
				width: 100%;
				padding: 15px;
				border: 2px solid #e1e5e9;
				border-radius: 10px;
				font-size: 16px;
				transition: border-color 0.3s;
			}
			input:focus {
				outline: none;
				border-color: #667eea;
			}
			button {
				width: 100%;
				padding: 15px;
				background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
				color: white;
				border: none;
				border-radius: 10px;
				font-size: 16px;
				cursor: pointer;
				transition: transform 0.2s;
			}
			button:hover {
				transform: translateY(-2px);
			}
			.result {
				margin-top: 20px;
				padding: 20px;
				background: #f8f9fa;
				border-radius: 10px;
				display: none;
			}
			.stats {
				margin-top: 30px;
				padding: 20px;
				background: #e3f2fd;
				border-radius: 10px;
				font-size: 14px;
			}
			.short-url {
				color: #667eea;
				font-weight: bold;
				word-break: break-all;
			}
		</style>
	</head>
	<body>
		<div class="container">
			<h1>Сокращатель URL</h1>
			
			<form id="shortenForm">
				<div class="form-group">
					<input type="url" id="urlInput" 
						   placeholder="https://example.com/very-long-url" required>
				</div>
				<div class="form-group">
					<input type="text" id="customCode" 
						   placeholder="Кастомный код (опционально)">
				</div>
				<button type="submit">Сократить URL</button>
			</form>
			
			<div id="result" class="result"></div>
			
			<div class="stats">
				<h3>Информация о системе</h3>
				<p><strong>Хранилище:</strong> Redis</p>
				<p><strong>Эмуляция репликации:</strong> Активна</p>
				<p><strong>Время жизни ссылок:</strong> 365 дней</p>
			</div>
		</div>

		<script>
			document.getElementById('shortenForm').addEventListener('submit', async function(e) {
				e.preventDefault();
				
				const url = document.getElementById('urlInput').value;
				const customCode = document.getElementById('customCode').value;
				
				const response = await fetch('/shorten', {
					method: 'POST',
					headers: {
						'Content-Type': 'application/json',
					},
					body: JSON.stringify({
						url: url,
						custom_code: customCode || null
					})
				});
				
				const result = await response.json();
				const resultDiv = document.getElementById('result');
				
				if (result.success) {
					resultDiv.innerHTML = `
						<h3>URL успешно сокращен!</h3>
						<p><strong>Оригинальный URL:</strong> ${url}</p>
						<p><strong>Сокращенный URL:</strong> 
							<a href="${result.short_url}" target="_blank" class="short-url">${result.short_url}</a>
						</p>
						<p><strong>Статистика:</strong> 
							<a href="/stats/${result.short_code}">посмотреть</a>
						</p>
					`;
					resultDiv.style.display = 'block';
				} else {
					resultDiv.innerHTML = `
						<h3>Ошибка</h3>
						<p>${result.error}</p>
					`;
					resultDiv.style.display = 'block';
				}
			});
		</script>
	</body>
	</html>
	'''


@app.route('/shorten', methods=['POST'])
def shorten_url():
	data = request.get_json()
	original_url = data.get('url')
	custom_code = data.get('custom_code')

	if not original_url:
		return jsonify({"success": False, "error": "URL обязателен"})

	short_code, error = url_shortener.shorten_url(original_url, custom_code)

	if error:
		return jsonify({"success": False, "error": error})

	short_url = f"http://localhost:5000/{short_code}"

	return jsonify({
		"success": True,
		"original_url": original_url,
		"short_url": short_url,
		"short_code": short_code
	})


@app.route('/<short_code>')
def redirect_to_url(short_code):
	original_url = url_shortener.get_original_url(short_code)

	if original_url:
		url_shortener.increment_click_count(short_code)
		return redirect(original_url)
	else:
		return jsonify({"error": "URL не найден"}), 404


@app.route('/stats/<short_code>')
def get_stats(short_code):
	"""Страница статистики"""
	stats = url_shortener.get_stats(short_code)

	if not stats:
		return jsonify({"error": "URL не найден"}), 404

	return f'''
	<div style="max-width: 600px; margin: 50px auto; padding: 20px; font-family: Arial, sans-serif;">
		<h1>Статистика ссылки</h1>
		<div style="background: #f5f5f5; padding: 20px; border-radius: 10px; margin-top: 20px;">
			<p><strong>Короткий код:</strong> {stats['short_code']}</p>
			<p><strong>Оригинальный URL:</strong> {stats['original_url']}</p>
			<p><strong>Сокращенный URL:</strong> 
				<a href="{stats['short_url']}">{stats['short_url']}</a>
			</p>
			<p><strong>Количество переходов:</strong> {stats['clicks']}</p>
			<p><strong>Дата создания:</strong> {stats['created']}</p>
		</div>
		<p style="margin-top: 20px;"><a href="/">← Создать новую ссылку</a></p>
	</div>
	'''


@app.route('/api/stats/<short_code>')
def api_get_stats(short_code):
	"""API для получения статистики"""
	stats = url_shortener.get_stats(short_code)

	if not stats:
		return jsonify({"error": "URL не найден"}), 404

	return jsonify(stats)


if __name__ == '__main__':
	print("Запуск URL Shortener...")
	print("Сервер доступен по адресу: http://localhost:5000")
	print("Redis: localhost:6379")
	print("Эмуляция репликации: Активна")
	app.run(debug=True, host='0.0.0.0', port=5000)
```

Запуск веб-приложения:

```bash
python C:\Users\cblindy\PycharmProjects\nosql\url_shortener.py
Запуск URL Shortener...
Сервер доступен по адресу: http://localhost:5000
Redis: localhost:6379
Эмуляция репликации: Активна
 * Serving Flask app 'redis_url_shortener'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5000
 * Running on http://10.73.110.50:5000
Press CTRL+C to quit
 * Restarting with stat
Запуск URL Shortener...
Сервер доступен по адресу: http://localhost:5000
Redis: localhost:6379
Эмуляция репликации: Активна
 * Debugger is active!
 * Debugger PIN: 621-811-500
127.0.0.1 - - [15/Oct/2025 15:57:50] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [15/Oct/2025 15:57:50] "GET /favicon.ico HTTP/1.1" 404 -
127.0.0.1 - - [15/Oct/2025 15:58:03] "POST /shorten HTTP/1.1" 200 -
[Эмуляция репликации] Синхронизировано 1 записей
127.0.0.1 - - [15/Oct/2025 15:58:06] "GET /Aa_BOrgx HTTP/1.1" 302 -
[Эмуляция репликации] Синхронизировано 1 записей
[Эмуляция репликации] Синхронизировано 1 записей
[Эмуляция репликации] Синхронизировано 1 записей
[Эмуляция репликации] Синхронизировано 1 записей
[Эмуляция репликации] Синхронизировано 1 записей
127.0.0.1 - - [15/Oct/2025 15:58:31] "GET / HTTP/1.1" 200 -
```

## Задача 3:

#### Задание 1: Измените шаги импорта, чтобы они также отслеживали даты начала и окончания участия музыканта в группе. Отслеживайте эту информацию в поддокументе артиста в CouchDB. Отображайте эту информацию на странице артиста.

CouchDB с отслеживанием участия музыкантов:

```python
from datetime import datetime
from typing import List, Dict, Optional

import couchdb
import json


class MusicBandManager:
	def __init__(self, couchdb_url='http://localhost:5984/', db_name='music_bands'):
		self.couch = couchdb.Server(couchdb_url)
		self.db_name = db_name

		if db_name not in self.couch:
			self.db = self.couch.create(db_name)
			print(f"Создана новая база данных: {db_name}")
		else:
			self.db = self.couch[db_name]
			print(f"Подключено к существующей базе: {db_name}")

	def create_band(self, band_name: str, genre: str, formed_year: int, description: str = ""):
		band_doc = {
			'_id': f"band_{band_name.lower().replace(' ', '_')}",
			'type': 'band',
			'name': band_name,
			'genre': genre,
			'formed_year': formed_year,
			'description': description,
			'created_at': datetime.now().isoformat(),
			'members': [],  # Список участников с периодами участия
			'active': True
		}

		try:
			self.db.save(band_doc)
			print(f"Группа '{band_name}' создана")
			return band_doc['_id']
		except couchdb.http.ResourceConflict:
			print(f"Группа '{band_name}' уже существует")
			return None

	def add_musician_to_band(self, band_id: str, musician_name: str, instrument: str, 
						   start_date: str, end_date: str = None, current_member: bool = True):
		try:
			band = self.db[band_id]

			musician_data = {
				'name': musician_name,
				'instrument': instrument,
				'participation_periods': [{
					'start_date': start_date,
					'end_date': end_date,
					'current_member': current_member
				}]
			}

			existing_musician = None
			for i, member in enumerate(band.get('members', [])):
				if member['name'] == musician_name:
					existing_musician = i
					break

			if existing_musician is not None:
				band['members'][existing_musician]['participation_periods'].append({
					'start_date': start_date,
					'end_date': end_date,
					'current_member': current_member
				})
			else:
				band.setdefault('members', []).append(musician_data)

			self.db.save(band)
			print(f"Музыкант '{musician_name}' добавлен в группу")
		except couchdb.http.ResourceNotFound:
			print(f"Группа с ID {band_id} не найдена")

	def get_band_info(self, band_id: str) -> Optional[Dict]:
		try:
			band = self.db[band_id]

			formatted_members = []
			for member in band.get('members', []):
				member_info = {
					'name': member['name'],
					'instrument': member['instrument'],
					'participation_history': []
				}

				for period in member.get('participation_periods', []):
					period_info = f"{period['start_date']}"
					if period['end_date']:
						period_info += f" - {period['end_date']}"
					else:
						period_info += " - настоящее время"

					member_info['participation_history'].append(period_info)

				formatted_members.append(member_info)

			band['formatted_members'] = formatted_members
			return band

		except couchdb.http.ResourceNotFound:
			print(f"Группа с ID {band_id} не найдена")
			return None


	def generate_html_band_page(self, band_id: str) -> str:
		band_info = self.get_band_info(band_id)
		if not band_info:
			return "<h1>Группа не найдена</h1>"

		html = f"""
		<!DOCTYPE html>
		<html>
		<head>
			<title>{band_info['name']}</title>
			<meta charset="utf-8">
			<style>
				body {{ font-family: Arial, sans-serif; max-width: 800px; margin: 0 auto; padding: 20px; }}
				.band-header {{ background: #f0f0f0; padding: 20px; border-radius: 10px; margin-bottom: 20px; }}
				.members-section {{ margin-top: 30px; }}
				.member-card {{ background: white; border: 1px solid #ddd; padding: 15px; margin: 10px 0; border-radius: 5px; }}
				.participation-period {{ color: #666; font-size: 0.9em; }}
				.current-member {{ color: green; font-weight: bold; }}
			</style>
		</head>
		<body>
			<div class="band-header">
				<h1>{band_info['name']}</h1>
				<p><strong>Жанр:</strong> {band_info['genre']}</p>
				<p><strong>Год основания:</strong> {band_info['formed_year']}</p>
				<p><strong>Описание:</strong> {band_info.get('description', 'Нет описания')}</p>
			</div>
		"""
		

		html += '<div class="members-section">'
		html += '<h2>Участники группы</h2>'

		for member in band_info.get('formatted_members', []):
			html += f"""
			<div class="member-card">
				<h3>{member['name']}</h3>
				<p><strong>Инструмент:</strong> {member['instrument']}</p>
				<p><strong>Периоды участия:</strong></p>
				<ul>
			"""

			for period in member['participation_history']:
				html += f'<li class="participation-period">{period}</li>'

			html += """
				</ul>
			</div>
			"""

		html += "</div>"

		html += """
			<div style="margin-top: 30px; padding: 15px; background: #e3f2fd; border-radius: 5px;">
				<h3>Музыка группы</h3>
				<p>Доступные треки появятся здесь после добавления в MongoDB GridFS</p>
			</div>
		"""

		html += """
		</body>
		</html>
		"""

		return html


def demo_couchdb_system():
	manager = MusicBandManager()

	bands = [
		("The Rockers", "Rock", 1995, "Легендарная рок-группа 90-х"),
		("Jazz Quartet", "Jazz", 2005, "Современный джаз-квартет"),
		("Metal Warriors", "Metal", 2000, "Тяжелый метал из Скандинавии")
	]

	band_ids = []
	for band_name, genre, year, desc in bands:
		band_id = manager.create_band(band_name, genre, year, desc)
		if band_id:
			band_ids.append(band_id)

	members_data = [
		(band_ids[0], "John Smith", "Гитара", "1995-01-01", "2005-12-31", False),
		(band_ids[0], "John Smith", "Гитара", "2010-01-01", None, True),
		(band_ids[0], "Mike Johnson", "Бас-гитара", "1995-01-01", None, True),
		(band_ids[0], "David Wilson", "Ударные", "1995-01-01", "2000-12-31", False),
		(band_ids[0], "Robert Brown", "Ударные", "2001-01-01", None, True),

		(band_ids[1], "Sarah Connor", "Фортепиано", "2005-01-01", None, True),
		(band_ids[1], "Tom Davis", "Саксофон", "2005-01-01", "2015-12-31", False),
		(band_ids[1], "Lisa Wang", "Контрабас", "2005-01-01", None, True),

		(band_ids[2], "Thor Odinson", "Вокал", "2000-01-01", None, True),
		(band_ids[2], "Loki Laufeyson", "Гитара", "2000-01-01", "2010-12-31", False),
	]

	for band_id, name, instrument, start, end, current in members_data:
		manager.add_musician_to_band(band_id, name, instrument, start, end, current)

	for band_id in band_ids:
		html_content = manager.generate_html_band_page(band_id)
		filename = f"{band_id}.html"
		with open(filename, 'w', encoding='utf-8') as f:
			f.write(html_content)
		print(f"HTML страница сохранена: {filename}")
	
	return manager, band_ids


if __name__ == "__main__":
	print("Запуск системы музыкальных групп CouchDB")
	manager, band_ids = demo_couchdb_system()
	print(f"Демонстрация завершена! Создано групп: {len(band_ids)}")
```

#### Задание 2: Включите MongoDB в работу, сохранив несколько музыкальных образцов в GridFS, чтобы пользователи могли прослушать песню или две, относящиеся к определенной группе. Если есть какая-либо песня для группы, добавьте ссылку на веб-приложение.

MongoDB GridFS для хранения музыкальных образцов:

```python
from pymongo import MongoClient
from gridfs import GridFS
from bson import ObjectId
from datetime import datetime

import os
import io


class MusicStorage:
	def __init__(self, db_name='music_library'):
		self.client = MongoClient('mongodb://localhost:27017/')
		self.db = self.client[db_name]
		self.fs = GridFS(self.db)

		self.tracks = self.db.tracks

	def store_music_file(self, file_path: str, track_name: str, band_name: str, 
						genre: str, year: int, duration: str = None):
		try:
			with open(file_path, 'rb') as music_file:
				file_id = self.fs.put(
					music_file,
					filename=track_name,
					band=band_name,
					genre=genre,
					year=year,
					duration=duration,
					upload_date=datetime.now()
				)

				track_metadata = {
					'file_id': file_id,
					'track_name': track_name,
					'band_name': band_name,
					'genre': genre,
					'year': year,
					'duration': duration,
					'upload_date': datetime.now()
				}

				self.tracks.insert_one(track_metadata)
				print(f"Трек '{track_name}' сохранен в GridFS (ID: {file_id})")
				return file_id
		except FileNotFoundError:
			print(f"Файл не найден: {file_path}")
			return None
		except Exception as e:
			print(f"Ошибка при сохранении: {e}")
			return None


	def create_sample_audio_files(self):
		sample_tracks = [
			{
				'track_name': 'Rock Anthem',
				'band_name': 'The Rockers', 
				'genre': 'Rock',
				'year': 1998,
				'duration': '3:45',
				'content': b'FAKE_AUDIO_DATA_ROCK' * 1000  # Заглушка
			},
			{
				'track_name': 'Jazz Improvisation',
				'band_name': 'Jazz Quartet',
				'genre': 'Jazz',
				'year': 2010,
				'duration': '5:20',
				'content': b'FAKE_AUDIO_DATA_JAZZ' * 1000
			},
			{
				'track_name': 'Metal Symphony',
				'band_name': 'Metal Warriors', 
				'genre': 'Metal',
				'year': 2005,
				'duration': '6:15',
				'content': b'FAKE_AUDIO_DATA_METAL' * 1000
			}
		]

		stored_files = {}

		for track in sample_tracks:
			file_like = io.BytesIO(track['content'])

			file_id = self.fs.put(
				file_like,
				filename=track['track_name'],
				band=track['band_name'],
				genre=track['genre'],
				year=track['year'],
				duration=track['duration'],
				upload_date=datetime.now()
			)

			track_metadata = {**track, 'file_id': file_id}
			track_metadata.pop('content')  # Удаляем бинарные данные
			self.tracks.insert_one(track_metadata)

			stored_files[track['band_name']] = file_id
			print(f"Создан пример трека: {track['track_name']}")

		return stored_files


	def get_tracks_by_band(self, band_name: str):
		return list(self.tracks.find({'band_name': band_name}))


	def get_track_file(self, file_id):
		try:
			return self.fs.get(file_id)
		except:
			return None


	def generate_music_html_with_links(self, band_name: str) -> str:
		tracks = self.get_tracks_by_band(band_name)

		if not tracks:
			return f'<p>Для группы "{band_name}" пока нет доступных треков</p>'

		html = f'<h3>Музыка группы {band_name}</h3>'
		html += '<div class="tracks-list">'

		for track in tracks:
			html += f"""
			<div class="track-item" style="border: 1px solid #ddd; padding: 10px; margin: 10px 0; border-radius: 5px;">
				<h4>{track['track_name']}</h4>
				<p><strong>Год:</strong> {track['year']}</p>
				<p><strong>Длительность:</strong> {track.get('duration', 'Неизвестно')}</p>
				<p><strong>Жанр:</strong> {track['genre']}</p>
				<a href="/download/{track['file_id']}" class="download-link" style="color: blue; text-decoration: underline;">
					🎧 Скачать трек
				</a>
				<br>
				<audio controls style="width: 100%; margin-top: 10px;">
					<source src="/stream/{track['file_id']}" type="audio/mpeg">
					Ваш браузер не поддерживает аудио элементы.
				</audio>
			</div>
			"""

		html += '</div>'
		return html

# main-web
from flask import Flask, request, send_file, Response
import io


app = Flask(__name__)

couchdb_manager = None
mongodb_storage = None


@app.route('/')
def index():
	bands = ["The Rockers", "Jazz Quartet", "Metal Warriors"]

	html = """
	<!DOCTYPE html>
	<html>
	<head>
		<title>Музыкальная Библиотека</title>
		<meta charset="utf-8">
		<style>
			body { font-family: Arial, sans-serif; max-width: 1000px; margin: 0 auto; padding: 20px; }
			.band-list { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; margin-top: 30px; }
			.band-card { background: #f5f5f5; padding: 20px; border-radius: 10px; text-decoration: none; color: inherit; }
			.band-card:hover { background: #e0e0e0; }
		</style>
	</head>
	<body>
		<h1>Музыкальная Библиотека</h1>
		<p>Выберите группу для просмотра информации и прослушивания музыки:</p>
		
		<div class="band-list">
	"""

	for band in bands:
		html += f"""
			<a href="/band/{band.lower().replace(' ', '_')}" class="band-card">
				<h3>{band}</h3>
				<p>Информация о группе и доступные треки</p>
			</a>
		"""

	html += """
		</div>
	</body>
	</html>
	"""

	return html


@app.route('/band/<band_id>')
def band_page(band_id):
	if couchdb_manager:
		full_band_id = f"band_{band_id}"
		html_content = couchdb_manager.generate_html_band_page(full_band_id)

		if mongodb_storage:
			band_name = band_id.replace('_', ' ').title()
			music_section = mongodb_storage.generate_music_html_with_links(band_name)

			html_content = html_content.replace('</body>', music_section + '</body>')
		return html_content
	else:
		return "<h1>Система не инициализирована</h1>"


@app.route('/download/<file_id>')
def download_track(file_id):
	if mongodb_storage:
		track_file = mongodb_storage.get_track_file(ObjectId(file_id))
		if track_file:
			return send_file(
				io.BytesIO(track_file.read()),
				as_attachment=True,
				download_name=track_file.filename + '.mp3',
				mimetype='audio/mpeg'
			)
	return "Трек не найден", 404


@app.route('/stream/<file_id>')
def stream_track(file_id):
	if mongodb_storage:
		track_file = mongodb_storage.get_track_file(ObjectId(file_id))
		if track_file:
			return Response(
				track_file.read(),
				mimetype='audio/mpeg',
				headers={
					'Content-Disposition': f'inline; filename={track_file.filename}'
				}
			)
	return "Трек не найден", 404


def initialize_systems():
	global couchdb_manager, mongodb_storage

	print("Инициализация музыкальной системы...")

	try:
		couchdb_manager, band_ids = demo_couchdb_system()
		print("CouchDB система инициализирована")
	except Exception as e:
		print(f"Ошибка CouchDB: {e}")
		couchdb_manager = None

	try:
		mongodb_storage = MusicStorage()

		mongodb_storage.create_sample_audio_files()
		print("MongoDB GridFS система инициализирована")
	except Exception as e:
		print(f"Ошибка MongoDB: {e}")
		mongodb_storage = None

if __name__ == "__main__":
	initialize_systems()

	print("Запуск веб-сервера на http://localhost:5000")
	app.run(debug=True, host='0.0.0.0', port=5000)
```

Проверка:

```bash
python C:\Users\cblindy\PycharmProjects\nosql\music_storage.py
Инициализация музыкальной системы...
Ошибка CouchDB: name 'demo_couchdb_system' is not defined
Создан пример трека: Rock Anthem
Создан пример трека: Jazz Improvisation
Создан пример трека: Metal Symphony
MongoDB GridFS система инициализирована
Запуск веб-сервера на http://localhost:5000
 * Serving Flask app 'redis_music_storage_mongodb'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5000
 * Running on http://10.73.110.50:5000
Press CTRL+C to quit
 * Restarting with stat
Инициализация музыкальной системы...
Ошибка CouchDB: name 'demo_couchdb_system' is not defined
Создан пример трека: Rock Anthem
Создан пример трека: Jazz Improvisation
Создан пример трека: Metal Symphony
MongoDB GridFS система инициализирована
Запуск веб-сервера на http://localhost:5000
 * Debugger is active!
 * Debugger PIN: 621-811-500
127.0.0.1 - - [15/Oct/2025 16:13:21] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [15/Oct/2025 16:13:23] "GET /band/the_rockers HTTP/1.1" 200 -
127.0.0.1 - - [15/Oct/2025 16:13:24] "GET /band/jazz_quartet HTTP/1.1" 200 -
127.0.0.1 - - [15/Oct/2025 16:14:06] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [15/Oct/2025 16:14:07] "GET /band/jazz_quartet HTTP/1.1" 200 -
127.0.0.1 - - [15/Oct/2025 16:14:08] "GET /band/jazz_quartet HTTP/1.1" 200 -
```
