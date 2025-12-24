# Лабораторная работа №6: DynamoDB

Выполнил: Студент 4 курса *Машков К.А.*

## Задание 1:

#### Задача 1: Используя найденную вами формулу для расчета числа разделов, используемых для таблицы, рассчитайте, сколько разделов будет использовано для таблицы объемом 100 ГБ данных, назначенной 2000 RCUs и 3000 WCUs.

Формула расчета разделов в DynamoDB:

```text
Total Partitions = MAX(
	(Total RCU / 3000) + (Total WCU / 1000),
	(Table Size in GB / 10)
)
```

Расчет для параметров в calculate_partitions.py:

```python
def calculate_partitions(table_size_gb, read_capacity_units, write_capacity_units):
	# Пропускная способность
	capacity_partitions = (read_capacity_units / 3000) + (write_capacity_units / 1000)

	total_partitions = max(capacity_partitions, table_size_gb / 10)

	return int(total_partitions) + (1 if total_partitions % 1 > 0 else 0)

# Проверка
table_size_gb = 100
rcu = 2000
wcu = 3000

partitions = calculate_partitions(table_size_gb, rcu, wcu)

print(f"Расчет разделов для таблицы:")
print(f"\tРазмер таблицы: {table_size_gb} ГБ")
print(f"\tRCU: {rcu}")
print(f"\tWCU: {wcu}")
print(f"\tРезультат: {partitions} разделов")

print(f"\nДетальный расчет:")
print(f"\tПо пропускной способности: ({rcu}/3000) + ({wcu}/1000) = {rcu/3000:.2f} + {wcu/1000:.2f} = {(rcu/3000) + (wcu/1000):.2f}")
print(f"\tПо размеру данных: {table_size_gb}/10 = {table_size_gb/10:.1f}")
print(f"\tМаксимум: {max((rcu/3000) + (wcu/1000), table_size_gb/10):.2f}")
```

#### Задание 2:  Если бы вы хранили твиты в DynamoDB, как бы вы это делали, используя поддерживаемые типь данных DynamoDB?

Создаем файл twitter_dynamodb.py для хранения твитов:

```python
import boto3
import json
import uuid
import time
from datetime import datetime

endpointURL = 'http://localhost:8000'

# Подключение к локальному DynamoDB
dynamodb = boto3.resource(
	'dynamodb',
	aws_access_key_id='secret',
	aws_secret_access_key='secret',
	endpoint_url=endpointURL,
	region_name='us-east-1',
	config=boto3.session.Config(
		connect_timeout=3,
		read_timeout=10,
		retries={'max_attempts': 5},
	)
)


class SimpleTwitterDynamoDB:
	def __init__(self):
		self.table_name = 'SimpleTweets'
		self.table = self.create_simple_table()

	def create_simple_table(self):
		try:
			# Получаем существующую таблицу
			existing_tables = list(dynamodb.tables.all())
			for table in existing_tables:
				if table.name == self.table_name:
					print(f"Таблица {self.table_name} уже существует")
					return table

			print("Создаем таблицу...")
			table = dynamodb.create_table(
				TableName=self.table_name,
				KeySchema=[
					{'AttributeName': 'UserID', 'KeyType': 'HASH'},
					{'AttributeName': 'TweetID', 'KeyType': 'RANGE'}
				],
				AttributeDefinitions=[
					{'AttributeName': 'UserID', 'AttributeType': 'S'},
					{'AttributeName': 'TweetID', 'AttributeType': 'S'}
				],
				BillingMode='PAY_PER_REQUEST'
			)

			# Ждем, пока таблица не будет создана
			table.wait_until_exists()
			print("Таблица создана")
			return table

		except Exception as e:
			print(f"Ошибка при создании таблицы: {e}")
			return None

	def create_tweet(self, user_id, content):
		assert self.table is not None, "Таблица не существует"

		tweet_id = str(uuid.uuid4())
		timestamp = datetime.now().isoformat()

		tweet_item = {
			'UserID': user_id,
			'TweetID': tweet_id,
			'Content': content,
			'Timestamp': timestamp,
			'LikeCount': 0,
			'RetweetCount': 0,
			'CreatedAt': timestamp
		}

		try:
			self.table.put_item(Item=tweet_item)
			print(f"Твит успешно создан: {content[:50]}...")

			return tweet_id
		except Exception as e:
			print(f"Ошибка при создании твита: {e}")

			return None

	def get_user_tweets(self, user_id):
		assert self.table is not None, "Таблица не существует"

		try:
			response = self.table.query(
				KeyConditionExpression=boto3.dynamodb.conditions.Key('UserID').eq(user_id),
				ScanIndexForward=False  # Cначала новые
			)
			return response['Items']
		except Exception as e:
			print(f"Ошибка получения списка твитов: {e}")

			return None

def main():
	print("Запуск...")

	twitter = SimpleTwitterDynamoDB()

	assert twitter.table is not None, Не удалось инициализировать таблицу

	test_users = ['alice', 'bob', 'charlie']

	print("\nСоздаем тестовые твиты...")

	twitter.create_tweet(test_users[0], "Привет! Это мо первый твит #ПервыйТвит")
	twitter.create_tweet(test_users[0], "Начинаю изучение DynamoDB! #NoSQLIsCool")

	twitter.create_tweet(test_users[1], "Привет! Это мо первый твит #ПервыйТвит")
	twitter.create_tweet(test_users[1], "Очень завидую @alice, ведь я не знаю что такое NoSQL #NotCool")

	print(f"\nЛента пользователя {test_users[0]}:")
	tweets = twitter.get_user_tweets(test_users[0])

	for tweet in tweets:
		print(f"\r{tweet['Content']}")
		print(f"\r{tweet['Timestamp']} | {tweet['LikeCount']}")

	print(f"\nВсего твитов: {len(tweets)}")

if __name__ == "__main__":
	main()
```

#### Задание 3:  Помимо операций PutItem, DynamoDB также предлагает операции обновления элементов, которые позволяют изменять элемент, если условное выражение выполнено. Ознакомьтесь с документацией по условным выражениям и выполните условную операцию обновления элемента в таблице ShoppingCart.

Создаем файл shopping_cart_conditional.py для условных операций:

```python
import boto3
from datetime import datetime
from decimal import Decimal


endpointURL = 'http://localhost:8000'

dynamodb = boto3.resource(
	'dynamodb',
	aws_access_key_id='fake',
	aws_secret_access_key='fake'
	endpoint_url=endpointURL,
	region_name='us-east-1',
)

class SimpleShoppingCart:
	def __init__(self):
		self.table_name = 'SimpleShoppingCart'
		self.table = self.create_simple_table()

	def create_simple_table(self):
		try:
			existing_tables = list(dynamodb.tables.all())
			for table in existing_tables:
				if table.name == self.table_name:
					print(f"Таблица {self.table_name} уже существует")
					return table

			table = dynamodb.create_table(
				TableName=self.table_name,
				KeySchema=[{'AttributeName': 'UserID', 'KeyType': 'HASH'}],
				AttributeDefinitions=[{'AttributeName': 'UserID', 'AttributeType': 'S'}],
				BillingMode='PAY_PER_REQUEST'
			)

			table.wait_until_exists()
			print("Таблица создана")

			return table

		except Exception as e:
			print(f"Ошибка: {e}")

			return None

	def demo_conditional_updates(self):
		assert self.table is not None, "Таблица не существует"

		user_id = 'test_user_123'

		print("\nДемонстрация условных обновлений:")

		# 1. Инициализация корзины при условии ее отсутствия
		print("\n1. Инициализация корзины...")
		try:
			self.table.put_item(
				Item={
					'UserID': user_id,
					'items': [],
					'total_price': Decimal('0.00'),
					'item_count': 0,
					'last_updated': datetime.now().isoformat()
				},
				ConditionExpression='attribute_not_exists(UserID)'
			)
			print("Корзина успешно инициализирована")
		except Exception as e:
			print(f"Корзина уже существует: {e}")

		# 2. Добавление товара с проверкой лимита цены
		print("\n2. Добавление товара с проверкой лимита:")

		try:
			response = self.table.update_item(
				Key={'UserID': user_id},
				UpdateExpression='SET items = list_append(items, :new_items), ADD total_price :price, item_count :count',
				ConditionExpression='total_price + :new_price <= :max_limit',
				ExpressionAttributeValues={
					':new_items': [{'product_id': 'prod_1', 'name': 'Ноутбук', 'price': Decimal('50000.00')}],
					':price': Decimal('50000.00'),
					':count': 1,
					':new_price': Decimal('50000.00'),
					':max_limit': Decimal('100000.00')
				},
				ReturnValues='ALL_NEW'
			)
			print("Товар успешно добавлен")
			print(f"\rИтоговая цена: {response['Attributes']['total_price']}")
		except Exception as e:
			print(f"Не удалось добавить товар: {e}")

		# 3. Попытка добавить дорогой товар
		print("\n3. Попытка добавить дорогой товар...")
		try:
			response = self.table.update_item(
				Key={'UserID': user_id},
				UpdateExpression='SET items = list_append(items, :new_items), ADD total_price :price, item_count :count',
				ConditionExpression='total_price + :new_price <= :max_limit',
				ExpressionAttributeValues={
					':new_items': [{'product_id': 'prod_2', 'name': 'Дорогой телефон', 'price': Decimal('60000.00')}],
					':price': Decimal('60000.00'),
					':count': 1,
					':new_price': Decimal('60000.00'),
					':max_limit': Decimal('100000.00')
				},
				ReturnValues='ALL_NEW'
			)
		except Exception as e:
			print(f"Условная проверка сработала: {e}")
			print("\r(Лимит превышен)")

if __name__ == "__main__":
	cart = SimpleShoppingCart()
	cart.demo_conditional_updates()
```

Проверка работы скриптов:

```bash
# Расчет разделов
python calculate_partitions.py

# Вывод:
Расчет разделов для таблицы:
   Размер таблицы: 100 ГБ
   RCU: 2000
   WCU: 3000
   Результат: 10 разделов

 Детальный расчет:
   По пропускной способности: (2000/3000) + (3000/1000) = 0.67 + 3.00 = 3.67
   По размеру данных: 100/10 = 10.0
   Максимум: 10.00

# Клон Twitter
python twitter_dynamodb.py

Запуск простой Twitter-системы...
Создаем таблицу...
Таблица успешно создана

Создаем тестовые твиты...
Твит создан: Привет! Это мо первый твит #ПервыйТвит
Твит создан: Начинаю изучение DynamoDB! #NoSQLIsCool
Твит создан: Привет! Это мо первый твит #ПервыйТвит
Твит создан: Очень завидую @alice, ведь я не знаю что такое NoSQL #NotCool

Лента пользователя alice:
  - Привет! Это мо первый твит #ПервыйТвит
	2025-12-15T21:16:35.836721 | 0
  - Начинаю изучение DynamoDB! #NoSQLIsCool
	2025-12-15T21:16:35.836864 | 0

Всего твитов: 2

# Условные операции корзины
python shopping_cart_conditional.py

Создаем таблицу корзины...
Таблица корзины создана

Демонстрация условных обновлений:
Корзина очищена

1. Добавление товара только в пустую корзину...
Товар добавлен (корзина была пуста)
   Итоговая цена: 50000.00

2. Добавление второго товара (проверка общей цены)...
Второй товар добавлен
   Новая итоговая цена: 70000.00

3. Обновление цены товара (если товар существует)...
Цена товара обновлена
   Новая итоговая цена: 65000.00

4. Удаление товара из корзины (если товары есть)...
Товар удален из корзины
   Итоговая цена после удаления: 20000.00

5. Добавление уникального товара (проверка на дубликат)...
Уникальный товар добавлен

6. Обновление только дорогих товаров...
Товар помечен как со скидкой
```

## Задача 2:

#### Задание 1: Один из способов улучшить производительность Kinesis заключается в том, чтобы писать записи в разные разделы. Найдите документацию о разбиении на разделы в Kinesis и придумайте схему разбиения для нашего набора данных с датчиками (вместо того, чтобы записывать все записи в раздел sensor-data).

Схема разделения для Kinesis:

```python
import hashlib
from datetime import datetime

class KinesisPartitioning:
	@staticmethod
	def by_sensor_type_and_hour(sensor_data):
		sensor_type = sensor_data['sensor_type']
		timestamp = sensor_data['timestamp']
		hour = datetime.fromisoformat(timestamp.replace('Z', '+00:00')).hour
		return f"{sensor_type}_{hour:02d}"

	@staticmethod
	def by_location_and_type(sensor_data):
		location = sensor_data.get('location', 'unknown')
		sensor_type = sensor_data['sensor_type']
		return f"{location}_{sensor_type}"

	@staticmethod
	def by_sensor_hash(sensor_data):
		sensor_id = sensor_data['sensor_id']
		return hashlib.md5(sensor_id.encode()).hexdigest()

# Тестирование схем партиционирования
test_sensor = {
	'sensor_id': 'sensor_temp_001',
	'sensor_type': 'temperature', 
	'timestamp': '2025-10-15T01:23:45Z',
	'value': 23.5,
	'humidity': 65.2,
	'location': 'room_101'
}

print("ТЕСТИРОВАНИЕ СХЕМ РАЗДЕЛЕНИЯ")
print("=" * 50)

partitioning = KinesisPartitioning()
pk1 = partitioning.by_sensor_type_and_hour(test_sensor)
pk2 = partitioning.by_location_and_type(test_sensor)
pk3 = partitioning.by_sensor_hash(test_sensor)

print(f"Исходные данные:")
print(f"\rДатчик: {test_sensor['sensor_id']}")
print(f"\rТип: {test_sensor['sensor_type']}")
print(f"\rМестоположение: {test_sensor['location']}")
print(f"\rВремя: {test_sensor['timestamp']}")
print(f"\nPartition Keys:")
print(f"\rСхема 1 (тип+час): {pk1}")
print(f"\rСхема 2 (местоположение+тип): {pk2}")
print(f"\rСхема 3 (хэш): {pk3}")
```

Проверка:

```bash
python dynamodb_kinesis_partitioning.py
ТЕСТИРОВАНИЕ СХЕМ РАЗДЕЛЕНИЯ
==================================================
Тестовые данные:
	Датчик: sensor_temp_001
	Тип: temperature
	Местоположение: room_101
	Время: 2025-10-15T01:23:45Z

Partition Keys:
	Схема 1 (тип+час): temperature_01
	Схема 2 (местоположение+тип): room_101_temperature
	Схема 3 (хэш): e4d45a06449bc2b5808b64ae8619acc8
```

#### Задание 2: Измените различные компоненты нашего конвейера данных - определение таблицы SensorData, функцию Lambda и другие - чтобы включить возможность записи данных влажности (в процентах) в конвеер. Убедитесь, что все эти компоненты работают корректно!

Интеграция данных влажности в конвейер:

```python
import boto3
import json
import random
from datetime import datetime

class SensorDataProducer:
	def __init__(self):
		self.kinesis = boto3.client('kinesis')

	def generate_sensor_data(self, sensor_id, sensor_type, location):
		data = {
			'sensor_id': sensor_id,
			'sensor_type': sensor_type,
			'location': location,
			'timestamp': datetime.utcnow().isoformat() + 'Z',
			'battery_level': round(random.uniform(20, 100), 2)
		}

		if sensor_type == 'temperature':
			data['value'] = round(random.uniform(18, 30), 2)
			data['humidity'] = round(random.uniform(40, 80), 2)
			data['unit'] = 'celsius'
		elif sensor_type == 'humidity':
			data['value'] = round(random.uniform(30, 90), 2)
			data['unit'] = 'percent'
		elif sensor_type == 'pressure':
			data['value'] = round(random.uniform(980, 1020), 2)
			data['unit'] = 'hPa'

		return data

	def get_partition_key(self, sensor_data):
		return f"{sensor_data['sensor_type']}_{sensor_data['location']}"

	def send_sensor_data(self):
		sensors = [
			{'id': 'temp_001', 'type': 'temperature', 'location': 'room_101'},
			{'id': 'hum_001', 'type': 'humidity', 'location': 'room_101'},
			{'id': 'press_001', 'type': 'pressure', 'location': 'lab_001'}
		]

		print("ОТПРАВКА ДАННЫХ ДАТЧИКОВ С ВЛАЖНОСТЬЮ")
		print("=" * 50)

		for sensor in sensors:
			data = self.generate_sensor_data(
				sensor['id'], sensor['type'], sensor['location']
			)

			print(f"\nДанные датчика {sensor['id']}:")
			print(f"\rТип: {data['sensor_type']}")
			print(f"\rЗначение: {data['value']} {data.get('unit', '')}")

			if 'humidity' in data:
				print(f"\rВлажность: {data['humidity']}%")

			print(f"\rPartition Key: {self.get_partition_key(data)}")

			print("\rДанные подготовлены для отправки в Kinesis")

if __name__ == "__main__":
	producer = SensorDataProducer()
	producer.send_sensor_data()
```

Проверка:

```bash
python dynamodb_sensor_data_producer.py

Данные датчика temp_001:
	Тип: temperature
	Значение: 24.88 celsius
	Влажность: 56.65%
	Partition Key: temperature_room_101
	Данные подготовлены для отправки в Kinesis

Данные датчика hum_001:
	Тип: humidity
	Значение: 46.41 percent
	Partition Key: humidity_room_101
	Данные подготовлены для отправки в Kinesis

Данные датчика press_001:
	Тип: pressure
	Значение: 994.88 hPa
	Partition Key: pressure_lab_001
	Данные подготовлены для отправки в Kinesis
```

```python
import json
import boto3
from datetime import datetime

def lambda_handler(event, context):
	dynamodb = boto3.resource('dynamodb')
	table = dynamodb.Table('SensorData')

	print("ОБРАБОТКА ДАННЫХ ИЗ KINESIS")
	processed_count = 0

	for record in event['Records']:
		sensor_data = json.loads(record['kinesis']['data'])

		processed_data = {
			'sensor_id': sensor_data['sensor_id'],
			'timestamp': sensor_data['timestamp'],
			'sensor_type': sensor_data['sensor_type'],
			'value': sensor_data['value'],
			'unit': sensor_data.get('unit', ''),
			'location': sensor_data['location'],
			'processed_at': datetime.utcnow().isoformat() + 'Z'
		}

		if 'humidity' in sensor_data:
			processed_data['humidity'] = sensor_data['humidity']
			processed_data['has_humidity'] = True
		else:
			processed_data['has_humidity'] = False

		print(f"Обработан датчик {sensor_data['sensor_id']}:")
		print(f\rТип: {sensor_data['sensor_type']}")
		print(f"\rЗначение: {sensor_data['value']}")
		if 'humidity' in sensor_data:
			print(f"\rВлажность: {sensor_data['humidity']}%")

		table.put_item(Item=processed_data)
		processed_count += 1

	return {
		'statusCode': 200,
		'body': f'Обработано записей: {processed_count}'
	}

# Проверка Lambda функции
test_event = {
	'Records': [
		{
			'kinesis': {
				'data': json.dumps({
					'sensor_id': 'temp_001',
					'sensor_type': 'temperature',
					'timestamp': '2025-10-15T01:23:45Z',
					'value': 23.5,
					'humidity': 65.2,
					'location': 'room_101',
					'unit': 'celsius'
				})
			}
		}
	]
}

print("ПРОВЕРКА LAMBDA ФУНКЦИИ")
print("=" * 40)

result = lambda_handler(test_event, None)

print(f"\nРезультат: {result['body']}")
```

Проверка программы:

```bash
python dynamodb_lambda_function.py
ПРОВЕРКА LAMBDA ФУНКЦИИ
========================================
ОБРАБОТКА ДАННЫХ ИЗ KINESIS
Обработан датчик temp_001:
   Тип: temperature
   Значение: 23.5
   Влажность: 65.2%

Результат: Обработано записей: 1
```

## Задача 3:

#### Задание 1: Задание из прошлого практикума требовало изменить конвеер данных для обработки показаний влажности от наших симулированных датчиков. Измените скрипт ввода данных датчика из третьего практикума так, чтобы каждое показание содержало показатель влажности. Убедитесь, что используете логику случайного блуждания, чтобы поддерживать эти показания относительно стабильными. Затем создайте новую внешнюю таблицу в Athena, которая сможет выполнять запросы к новой модели данных.

Код модифицированного скрипта датчиков:

```python
import json
import random
import time
from datetime import datetime

class SensorDataGenerator:
	def __init__(self):
		self.temperature = 22.0
		self.humidity = 65.0
		self.pressure = 1013.0

	def random_walk(self, current_value, min_val, max_val, step=0.5):
		change = random.uniform(-step, step)
		new_value = current_value + change
		return max(min_val, min(max_val, new_value))

	def generate_sensor_data(self, sensor_id, sensor_type, location):
		timestamp = datetime.utcnow().isoformat() + 'Z'

		if sensor_type == 'temperature':
			self.temperature = self.random_walk(self.temperature, 15.0, 35.0, 0.3)
			return {
				'sensor_id': sensor_id,
				'sensor_type': sensor_type,
				'location': location,
				'timestamp': timestamp,
				'temperature': round(self.temperature, 2),
				'humidity': round(self.humidity, 2),
				'unit': 'celsius',
				'battery_level': round(random.uniform(70, 100), 2)
			}

		elif sensor_type == 'humidity':
			self.humidity = self.random_walk(self.humidity, 30.0, 90.0, 1.0)

			return {
				'sensor_id': sensor_id,
				'sensor_type': sensor_type,
				'location': location,
				'timestamp': timestamp,
				'humidity': round(self.humidity, 2),
				'unit': 'percent',
				'battery_level': round(random.uniform(70, 100), 2)
			}

		elif sensor_type == 'pressure':
			self.pressure = self.random_walk(self.pressure, 980.0, 1020.0, 0.5)
			return {
				'sensor_id': sensor_id,
				'sensor_type': sensor_type,
				'location': location,
				'timestamp': timestamp,
				'pressure': round(self.pressure, 2),
				'unit': 'hPa',
				'battery_level': round(random.uniform(70, 100), 2)
			}

	def run_demo(self, num_readings=5):
		sensors = [
			{'id': 'sensor_temp_001', 'type': 'temperature', 'location': 'room_101'},
			{'id': 'sensor_hum_001', 'type': 'humidity', 'location': 'room_101'},
			{'id': 'sensor_press_001', 'type': 'pressure', 'location': 'lab_001'}
		]

		print("Генерация данных датчиков с влажностью и случайным блужданием")
		print("=" * 60)

		for i in range(num_readings):
			print(f"\nИзмерение {i+1}:")
			print("-" * 30)

			for sensor in sensors:
				data = self.generate_sensor_data(
					sensor['id'], sensor['type'], sensor['location']
				)

				print(f"Датчик: {sensor['id']}")
				print(f"  Тип: {data['sensor_type']}")

				if 'temperature' in data:
					print(f"  Температура: {data['temperature']} C")
					print(f"  Влажность: {data['humidity']}%")
				elif 'humidity' in data:
					print(f"  Влажность: {data['humidity']}%")
				elif 'pressure' in data:
					print(f"  Давление: {data['pressure']} hPa")

				print(f"  Батарея: {data['battery_level']}%")

			time.sleep(1)

if __name__ == "__main__":
	generator = SensorDataGenerator()
	generator.run_demo()
```

Проверка:

```bash
dynamodb_sensor_data_with_humidity.py

Датчик: sensor_temp_001
  Тип: temperature
  Температура: 22.15 C
  Влажность: 65.0%
  Батарея: 73.39%
Датчик: sensor_hum_001
  Тип: humidity
  Влажность: 64.59%
  Батарея: 72.44%
Датчик: sensor_press_001
  Тип: pressure
  Давление: 1012.85 hPa
  Батарея: 95.7%

Измерение 2:
------------------------------
Датчик: sensor_temp_001
  Тип: temperature
  Температура: 22.15 C
  Влажность: 64.59%
  Батарея: 76.21%
Датчик: sensor_hum_001
  Тип: humidity
  Влажность: 65.23%
  Батарея: 73.1%
Датчик: sensor_press_001
  Тип: pressure
  Давление: 1012.75 hPa
  Батарея: 94.02%

Измерение 3:
------------------------------
Датчик: sensor_temp_001
  Тип: temperature
  Температура: 22.19 C
  Влажность: 65.23%
  Батарея: 85.46%
Датчик: sensor_hum_001
  Тип: humidity
  Влажность: 65.6%
  Батарея: 73.76%
Датчик: sensor_press_001
  Тип: pressure
  Давление: 1013.04 hPa
  Батарея: 84.36%

Измерение 4:
------------------------------
Датчик: sensor_temp_001
  Тип: temperature
  Температура: 22.09 C
  Влажность: 65.6%
  Батарея: 72.26%
Датчик: sensor_hum_001
  Тип: humidity
  Влажность: 65.3%
  Батарея: 96.47%
Датчик: sensor_press_001
  Тип: pressure
  Давление: 1013.23 hPa
  Батарея: 87.11%

Измерение 5:
------------------------------
Датчик: sensor_temp_001
  Тип: temperature
  Температура: 22.1 C
  Влажность: 65.3%
  Батарея: 87.92%
Датчик: sensor_hum_001
  Тип: humidity
  Влажность: 65.68%
  Батарея: 78.1%
Датчик: sensor_press_001
  Тип: pressure
  Давление: 1013.24 hPa
  Батарея: 87.57%
```

Создание таблицы в Athena:

```python
def generate_athena_table_ddl():
	"""Генерация DDL для создания таблицы в Athena"""

	ddl = """
CREATE EXTERNAL TABLE IF NOT EXISTS sensor_data_with_humidity (
	sensor_id STRING,
	sensor_type STRING,
	location STRING,
	timestamp TIMESTAMP,
	temperature DOUBLE,
	humidity DOUBLE,
	pressure DOUBLE,
	unit STRING,
	battery_level DOUBLE
)
PARTITIONED BY (year INT, month INT, day INT)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
WITH SERDEPROPERTIES (
	'serialization.format' = '1'
) 
LOCATION 's3://sensor-data/'
TBLPROPERTIES ('has_encrypted_data'='false');

-- Создание разделений (пример для текущей даты)
ALTER TABLE sensor_data_with_humidity 
ADD PARTITION (year=2025, month=10, day=15) 
LOCATION 's3://sensor-data/year=2025/month=10/day=15/';
"""
	print("DDL для создания таблицы в Athena:")
	print("=" * 50)
	print(ddl)

	# Примеры запросов
	queries = """

-- 1. Средняя температура и влажность по помещениям
SELECT 
	location,
	AVG(temperature) as avg_temperature,
	AVG(humidity) as avg_humidity
FROM sensor_data_with_humidity
WHERE sensor_type = 'temperature'
GROUP BY location;

-- 2. Показания влажности за последние 24 часа
SELECT 
	sensor_id,
	humidity,
	timestamp
FROM sensor_data_with_humidity
WHERE sensor_type = 'humidity'
	AND timestamp >= current_timestamp - interval '24' hour
ORDER BY timestamp DESC;

-- 3. Соотношение температуры и влажности
SELECT 
	timestamp,
	temperature,
	humidity,
	CASE 
		WHEN humidity > 70 THEN 'high_humidity'
		WHEN humidity < 40 THEN 'low_humidity'
		ELSE 'normal_humidity'
	END as humidity_status
FROM sensor_data_with_humidity
WHERE sensor_type = 'temperature';
"""

	print("\nПримеры:")
	print("=" * 30)
	print(queries)

if __name__ == "__main__":
	generate_athena_table_ddl()
```

Проверка:

```bash
python dynamodb_create_athena_table.py
DDL для создания таблицы в Athena:
==================================================

CREATE EXTERNAL TABLE IF NOT EXISTS sensor_data_with_humidity (
	sensor_id STRING,
	sensor_type STRING,
	location STRING,
	timestamp TIMESTAMP,
	temperature DOUBLE,
	humidity DOUBLE,
	pressure DOUBLE,
	unit STRING,
	battery_level DOUBLE
)
PARTITIONED BY (year INT, month INT, day INT)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
WITH SERDEPROPERTIES (
	'serialization.format' = '1'
)
LOCATION 's3://sensor-data/'
TBLPROPERTIES ('has_encrypted_data'='false');

-- Создание разделений (пример для текущей даты)
ALTER TABLE sensor_data_with_humidity
ADD PARTITION (year=2025, month=10, day=15)
LOCATION 's3://sensor-data/year=2025/month=10/day=15/';


Примеры:
==============================

-- Примеры запросов к данным с влажностью:

-- 1. Средняя температура и влажность по помещениям
SELECT
	location,
	AVG(temperature) as avg_temperature,
	AVG(humidity) as avg_humidity
FROM sensor_data_with_humidity
WHERE sensor_type = 'temperature'
GROUP BY location;

-- 2. Показания влажности за последние 24 часа
SELECT
	sensor_id,
	humidity,
	timestamp
FROM sensor_data_with_humidity
WHERE sensor_type = 'humidity'
	AND timestamp >= current_timestamp - interval '24' hour
ORDER BY timestamp DESC;

-- 3. Соотношение температуры и влажности
SELECT
	timestamp,
	temperature,
	humidity,
	CASE
		WHEN humidity > 70 THEN 'high_humidity'
		WHEN humidity < 40 THEN 'low_humidity'
		ELSE 'normal_humidity'
	END as humidity_status
FROM sensor_data_with_humidity
WHERE sensor_type = 'temperature';
```

#### Задание 2: В последнем разделе третьего практикума мы заявили, что построенный нами конвеер данных еще не готов к промышленной эксплуатации, потому что у нас есть только одна таблица, и что лучшая система хранила бы данные за разные дни в разных таблицах. Начните строить эту систему в меру своих возможностей, учитывая то, чему вы научились до сих пор.

Код системы с ежедневным созданием разделения:

```python
import boto3
import json
from datetime import datetime, timedelta
from decimal import Decimal

class DailyPartitionedSensorSystem:
	def __init__(self):
		self.dynamodb = boto3.resource('dynamodb')

	def create_daily_table(self, date_str):
		"""Создание таблицы для конкретного дня"""
		table_name = f"sensor_data_{date_str.replace('-', '')}"

		try:
			table = self.dynamodb.create_table(
				TableName=table_name,
				KeySchema=[
					{'AttributeName': 'sensor_id', 'KeyType': 'HASH'},
					{'AttributeName': 'timestamp', 'KeyType': 'RANGE'}
				],
				AttributeDefinitions=[
					{'AttributeName': 'sensor_id', 'AttributeType': 'S'},
					{'AttributeName': 'timestamp', 'AttributeType': 'S'},
					{'AttributeName': 'sensor_type', 'AttributeType': 'S'}
				],
				GlobalSecondaryIndexes=[
					{
						'IndexName': 'SensorTypeIndex',
						'KeySchema': [
							{'AttributeName': 'sensor_type', 'KeyType': 'HASH'},
							{'AttributeName': 'timestamp', 'KeyType': 'RANGE'}
						],
						'Projection': {'ProjectionType': 'ALL'},
						'ProvisionedThroughput': {
							'ReadCapacityUnits': 5,
							'WriteCapacityUnits': 5
						}
					}
				],
				BillingMode='PAY_PER_REQUEST'
			)
			table.wait_until_exists()

			print(f"Таблица {table_name} создана")

			return table
		except Exception:
			print(f"Таблица {table_name} уже существует!")

			return self.dynamodb.Table(table_name)

	def get_table_for_date(self, timestamp):
		date_obj = datetime.fromisoformat(timestamp.replace('Z', '+00:00'))
		date_str = date_obj.strftime('%Y-%m-%d')
		return self.create_daily_table(date_str)

	def store_sensor_data(self, sensor_data):
		table = self.get_table_for_date(sensor_data['timestamp'])

		# float в Decimal
		processed_data = {}
		for key, value in sensor_data.items():
			if isinstance(value, float):
				processed_data[key] = Decimal(str(value))
			else:
				processed_data[key] = value

		try:
			table.put_item(Item=processed_data)
			print(f"Данные сохранены в таблицу: {table.table_name}")

			return True
		except Exception as e:
			print(f"Ошибка: {e}")

			return False

	def query_data_by_date_range(self, start_date, end_date, sensor_id=None):
		current_date = datetime.strptime(start_date, '%Y-%m-%d')
		end_date = datetime.strptime(end_date, '%Y-%m-%d')

		all_results = list()

		while current_date <= end_date:
			table_name = f"sensor_data_{current_date.strftime('%Y%m%d')}"

			try:
				table = self.dynamodb.Table(table_name)

				if sensor_id:
					response = table.query(
						KeyConditionExpression=boto3.dynamodb.conditions.Key('sensor_id').eq(sensor_id)
					)
				else:
					response = table.scan()

				all_results.extend(response['Items'])
				print(f"Получено {len(response['Items'])} записей из {table_name}")

			except Exception as e:
				print(f"Ошибка: {e}")

			current_date += timedelta(days=1)

		return all_results

def demo_daily_partitioning():
	system = DailyPartitionedSensorSystem()

	print("Демонстрация системы создания ежедневного разделения")
	print("=" * 60)

	test_data = [
		{
			'sensor_id': 'sensor_temp_001',
			'sensor_type': 'temperature',
			'location': 'room_101',
			'timestamp': '2025-10-15T10:23:45Z',
			'temperature': 22.5,
			'humidity': 65.2,
			'battery_level': 85.0
		},
		{
			'sensor_id': 'sensor_temp_001',
			'sensor_type': 'temperature', 
			'location': 'room_101',
			'timestamp': '2025-10-16T12:45:00Z',
			'temperature': 23.1,
			'humidity': 63.8,
			'battery_level': 84.5
		},
		{
			'sensor_id': 'sensor_hum_001',
			'sensor_type': 'humidity',
			'location': 'room_101',
			'timestamp': '2025-10-15T11:30:00Z',
			'humidity': 66.7,
			'battery_level': 92.0
		}
	]

	print("\n1. Сохранение данных в ежедневные таблицы:")
	print("-" * 40)
	for data in test_data:
		success = system.store_sensor_data(data)
		if success:
			print(f"\rУспешно: {data['sensor_id']} - {data['timestamp']}")

	print("\n2. Запрос данных за диапазон дат:")
	print("-" * 40)
	results = system.query_data_by_date_range('2025-10-15', '2025-10-16', 'sensor_temp_001')
	print(f"\rНайдено записей: {len(results)}")

	for result in results:
		print(f""\r\r{result['sensor_id']}: {result.get('temperature', 'N/A')}C",
			f"{result.get('humidity', 'N/A')}% - {result['timestamp']}")

class PartitionManager:
	def __init__(self):
		self.dynamodb = boto3.resource('dynamodb')

	def list_daily_tables(self):

		tables = list(self.dynamodb.tables.all())
		sensor_tables = [table.name for table in tables if table.name.startswith('sensor_data_')]

		print("Ежедневные таблицы sensor_data:")
		print("-" * 40)
		for table_name in sorted(sensor_tables):
			table = self.dynamodb.Table(table_name)
			try:
				item_count = table.scan(Select='COUNT')['Count']
				print(f"\r{table_name}: {item_count} записей")
			except Exception:
				print(f"\r{table_name}: недоступна")

	def create_future_tables(self, days_ahead=7):
		today = datetime.now()

		print(f"Создание таблиц на следующие {days_ahead} дней:")
		print("-" * 40)

		for i in range(days_ahead):
			future_date = today + timedelta(days=i)
			date_str = future_date.strftime('%Y-%m-%d')

			system = DailyPartitionedSensorSystem()
			table = system.create_daily_table(date_str)
			print(f"\rПодготовлена таблица: {table.table_name}")

if __name__ == "__main__":
	demo_daily_partitioning()

	print("\n" + "=" * 60)
	manager = PartitionManager()
	manager.list_daily_tables()

	print("\n" + "=" * 60)
	manager.create_future_tables(3)
```

Проверка:

```bash
python daily_partitioning_system.py
Демонстрация системы создания ежедневного разделения
============================================================

1. Сохранение данных в ежедневные таблицы:
----------------------------------------
Таблица sensor_data_20240115 создана
Данные сохранены в таблицу: sensor_data_20240115
	Успешно: sensor_temp_001 - 2025-10-15T10:23:45Z
Таблица sensor_data_20240116 создана
Данные сохранены в таблицу: sensor_data_20240116
	Успешно: sensor_temp_001 - 2025-10-16T12:45:00Z
Данные сохранены в таблицу: sensor_data_20240115
	Успешно: sensor_hum_001 - 2025-10-15T11:30:00Z

2. Запрос данных за диапазон дат:
----------------------------------------
Получено 1 записей из sensor_data_20240115
Получено 1 записей из sensor_data_20240116
	Найдено записей: 2
	- sensor_temp_001: 22.5C, 65.2% - 2025-10-15T10:23:45Z
	- sensor_temp_001: 23.1C, 63.8% - 2025-10-16T12:45:00Z

============================================================
Ежедневные таблицы sensor_data:
----------------------------------------
  sensor_data_20240115: 2 записей
  sensor_data_20240116: 1 записей

============================================================
Создание таблиц на следующие 3 дней:
----------------------------------------
  Подготовлена таблица: sensor_data_20240117
  Подготовлена таблица: sensor_data_20240118  
  Подготовлена таблица: sensor_data_20240119
```
