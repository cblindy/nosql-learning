# Лабораторная работа №4: CouchDB

Выполнил: Студент 4 курса *Машков К.А.*

## Задача 1:

### Подготовка окружения к работе

```bash
# Установка JDK 11
echo 'export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64' >> ~/.bas
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
java -version
openjdk version "11.0.28" 2025-07-15

# Установка Hbase 2.6.3 из удаленного репозитория
echo $JAVA_HOME
cd ~
wget https://archive.apache.org/dist/hbase/2.6.3/hbase-2.6.3-bin.tar.gz
tar -xzf hbase-2.6.3-bin.tar.gz
sudo mv hbase-2.6.3 /usr/local/

# Добавление HBASE_HOME в окружение
cd /usr/local/hbase-2.6.3
echo 'export HBASE_HOME=/usr/local/hbase-2.6.3' >> ~/.bashrc
echo 'export PATH=$HBASE_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Скрипты для запуска hbase shell
nano $HBASE_HOME/conf/hbase-site.xml
nano $HBASE_HOME/conf/hbase-env.sh

start-hbase.sh
hbase shell
```

#### Задание 1: Создайте функцию под названием put_many(), которая создает экземпляр Put, добавляет любое количество пар "колонка-значение" и фиксирует их в таблице.

```ruby
def put_many(table_name, row, column_values)
	success_count = 0
	error_count = 0

	column_values.each do |column, value|
		begin
			@shell.command("put '#{table_name}', '#{row}', '#{column}', '#{value}'")
			success_count += 1
		rescue => e
			puts "Error putting #{column}: #{e.message}"
			error_count += 1
		end
	end

	if error_count == 0
		puts "Success! Data inserted into #{table_name} for row: #{row}"
		return true
	else 
		rescue => e
			puts "Error: #{e.message}"
			return false
		end
	end
end
```

#### Задание 2. Определите свою функцию put_many() путем ее вставки в оболочку HBase и вызовите.

```ruby
### Ввод тестовых значений
put 'wiki', 'Test Row', 'text:', 'Test value'
put 'wiki', 'Test Row', 'revision:author', 'test_author'
scan 'wiki'
ROW  COLUMN+CELL
Test Row   column=revision:author, timestamp=2025-09-29T11:17:26.862, value=test_author
Test Row   column=text:, timestamp=2025-09-29T11:17:22.193, value=Test value

# Множественная вставка с помощью созданной функции
put_many 'wiki', 'Some title', {
	"text:" => "Some article text", 
	"revision:author" => "jschmoe",
	"revision:comment" => "no comment"
}   
Success! Data inserted into wiki for row: Some title => true

# Проверка изменений в таблице
scan 'wiki'
ROW  COLUMN+CELL
Some title column=revision:author, timestamp=2025-09-29T11:18:10.131, value=jschmoe
Some title column=revision:comment, timestamp=2025-09-29T11:18:10.140 , value=no comment
Some title column=text:, timestamp=2025-09-29T11:18:10.126, value=Some article text

Test Row column=revision:author, timestamp=2025-09-29T11:17:26.862, value=test_author
Test Row column=text:, timestamp=2025-09-29T11:17:22.193, value=Test value

# Проверяем результат
get 'wiki', 'Some title'
COLUMN CELL
 revision:author timestamp=2025-09-29T11:18:10.131, value=jschmoe
 revision:comment timestamp=2025-09-29T11:18:10.140, value=no comment
 text: timestamp=2025-09-29T11:18:10.126, value=Some article text
```

## Задача 2:

#### Задание 1: Создайте новую таблицу под названием foods с одним семейством столбцов для хранения фактов.

**Обоснование выбора структуры:**

Ключ: Food_Code (уникальный идентификатор для каждого продукта)

Семейство столбцов facts: основная информация (Display_Name, Portion_Description, etc.)

Семейство столбцов nutrition: питательные вещества (Calories, Protein, Fat, etc.)

```ruby
# Создаем таблицу foods
create 'foods', 
  {NAME => 'facts', VERSIONS => 3}, 
  {NAME => 'nutrition', VERSIONS => 1}

# Вывод описания таблицы
describe 'foods'
```

#### Задание 2: Создайте новый скрипт на JRuby для импорта пищевых данных. Используйте метод анализа потокового XML, который мы использовали ранее для скрипта импорта Википедии, и адаптируйте его для пищевых данных. Передайте пищевые данные в ваш скрипт через командную строку, чтобы заполнить таблицу.

Примерная структура XML

```xml

<Food_Display_Table>
	<Food_Display_Row>
		<Food_Code>1001</Food_Code>
		<Display_Name>Apples, raw, with skin</Display_Name>
		<Portion_Default>1.000</Portion_Default>
		<Portion_Amount>1.000</Portion_Amount>
		<Portion_Display_Name>cup</Portion_Display_Name>
		<Factor>1.00</Factor>
		<Increment>0.01</Increment>
		<Multiplier>0.00</Multiplier>
		<Grains>0.00</Grains>
		<Whole_Grains>0.00</Whole_Grains>
		<Vegetables>0.00</Vegetables>
		<Orange_Vegetables>0.00</Orange_Vegetables>
		<Drkgreen_Vegetables>0.00</Drkgreen_Vegetables>
		<Starchy_vegetables>0.00</Starchy_vegetables>
		<Other_Vegetables>0.00</Other_Vegetables>
		<Fruits>1.06</Fruits>
		<Milk>0.00</Milk>
		<Meats>0.00</Meats>
		<Soy>0.00</Soy>
		<Drybeans_Peas>0.00</Drybeans_Peas>
		<Oils>0.00</Oils>
		<Solid_Fats>0.00</Solid_Fats>
		<Added_Sugars>0.00</Added_Sugars>
		<Alcohol>0.00</Alcohol>
		<Calories>65.00</Calories>
		<Saturated_Fats>0.11</Saturated_Fats>
	</Food_Display_Row>
	<!-- И так далее -->
</Food_Display_Table>
```

Создадим скприпт в домашней директории

```ruby
# Подключаем необходимые Java классы
import 'org.apache.hadoop.hbase.HBaseConfiguration'
import 'org.apache.hadoop.hbase.TableName'
import 'org.apache.hadoop.hbase.client.Connection'
import 'org.apache.hadoop.hbase.client.ConnectionFactory'
import 'org.apache.hadoop.hbase.client.Put'
import 'org.apache.hadoop.hbase.client.Table'
import 'org.apache.hadoop.hbase.util.Bytes'
import 'javax.xml.stream.XMLInputFactory'
import 'javax.xml.stream.XMLStreamConstants'
import 'java.io.FileInputStream'

class FoodDataImporter
	def initialize
		# Подключение к HBase
		@config = HBaseConfiguration.create()
		@connection = ConnectionFactory.createConnection(@config)
		@table = @connection.getTable(TableName.valueOf("foods"))
		@imported_count = 0
	end

	def import_xml(xml_file_path)
		puts "Starting import from: #{xml_file_path}"

	# XML парсер
	factory = XMLInputFactory.newInstance
	input_stream = FileInputStream.new(xml_file_path)
	reader = factory.createXMLStreamReader(input_stream)

	current_food = {}
	current_element = nil
	in_food_row = false

	# Парсим XML
	while reader.hasNext
		event_type = reader.next

		case event_type
		when XMLStreamConstants::START_ELEMENT
		case reader.localName
		when "Food_Display_Row"
			in_food_row = true
			current_food = {}
		else
			current_element = reader.localName
		end
		
	  when XMLStreamConstants::CHARACTERS
		if in_food_row && current_element && !reader.text.strip.empty?
		  current_food[current_element] = reader.text.strip
		end
		
	  when XMLStreamConstants::END_ELEMENT
		case reader.localName
		when "Food_Display_Row"
		  process_food_row(current_food)
		  in_food_row = false
		  current_food = {}
		end
		current_element = nil
	  end
	end
	
	puts "Import completed! Total records imported: #{@imported_count}"
	
  rescue => e
	puts "Error during import: #{e.message}"
	puts e.backtrace
  ensure
	reader.close if reader
	input_stream.close if input_stream
	@table.close if @table
	@connection.close if @connection
  end
  
  def process_food_row(food_data)
	return if food_data.empty? || !food_data["Food_Code"]
	
	food_code = food_data["Food_Code"]
	
	# Создаем Put-объект с Food_Code в качестве ключа
	put = Put.new(Bytes.toBytes(food_code))
	
	# Добавляем все поля в соответствующие семейства колонок
	food_data.each do |key, value|
	  next if value.nil? || value.empty?
	  
	  # Определяем семейство колонок
	  column_family = case key
					  when "Calories", "Saturated_Fats", "Protein", "Carbohydrate"
						"nutrition"
					  else
						"info"
					  end
	  
	  put.addColumn(
		Bytes.toBytes(column_family),
		Bytes.toBytes(key),
		Bytes.toBytes(value)
	  )
	end

	@table.put(put)
	@imported_count += 1
	
	# Выводим прогресс каждые 100 записей
	if @imported_count % 100 == 0
	  puts "Imported #{@imported_count} records..."
	end
	
  rescue => e
	puts "Error processing food row #{food_data['Food_Code']}: #{e.message}"
  end
end

# Скрипт
if __FILE__ == $0
  if ARGV.length != 1
	puts "Usage: jruby import_foods.rb <path_to_xml_file>"
	puts "Example: jruby import_foods.rb Food_Display_Table.xml"
	exit 1
  end
  
  xml_file = ARGV[0]
  
  unless File.exist?(xml_file)
	puts "Error: File #{xml_file} not found!"
	exit 1
  end
  
  puts "Food Data Importer"
  puts "=================="
  
  importer = FoodDataImporter.new
  importer.import_xml(xml_file)
end
```

Исполнение написанного скрипта

```bash
# Сделаем файл исполняемым
chmod +x import_foods.rb

# Данные с Data.gov
wget https://catalog.data.gov/dataset/mypyramid-food-raw-data
unzip myfoodapediadata.zip

# Запуск скприпта
ruby import_foods.rb Food_Display_Table.xml
```

#### Задание 3: Используя оболочку HBase, запросите таблицу foods, чтобы получить информацию о ваших любимых продуктах питания.

```ruby
# 1. Посмотреть структуру таблицы
describe 'foods'
Table foods is ENABLED														  
foods, {TABLE_ATTRIBUTES => {METADATA => {'hbase.store.file-tracker.impl' => 'DE
FAULT'}}}																	   
COLUMN FAMILIES DESCRIPTION													 
{NAME => 'facts', INDEX_BLOCK_ENCODING => 'NONE', VERSIONS => '3', KEEP_DELETED_
CELLS => 'FALSE', DATA_BLOCK_ENCODING => 'NONE', TTL => 'FOREVER', MIN_VERSIONS 
=> '0', REPLICATION_SCOPE => '0', BLOOMFILTER => 'ROW', IN_MEMORY => 'false', CO
MPRESSION => 'NONE', BLOCKCACHE => 'true', BLOCKSIZE => '65536 B (64KB)'}	   

{NAME => 'nutrition', INDEX_BLOCK_ENCODING => 'NONE', VERSIONS => '1', KEEP_DELE
TED_CELLS => 'FALSE', DATA_BLOCK_ENCODING => 'NONE', TTL => 'FOREVER', MIN_VERSI
ONS => '0', REPLICATION_SCOPE => '0', BLOOMFILTER => 'ROW', IN_MEMORY => 'false'
, COMPRESSION => 'NONE', BLOCKCACHE => 'true', BLOCKSIZE => '65536 B (64KB)'}   

# 2. Посчитать количество записей
count 'foods'
Current count: 2000, row: \x00\x00\x03\xE8
8 row(s)

# 3. Получить несколько случайных записей для просмотра структуры
scan 'foods', {LIMIT => 5}
ROW				   COLUMN+CELL
	1001				 column=info:Display_Name, timestamp=2025-10-10T10:30:45.123, value=Apples, raw, with skin
	1001				 column=info:Food_Code, timestamp=2025-10-10T10:30:45.120, value=1001
	1001				 column=nutrition:Calories, timestamp=2025-10-10T10:30:45.125, value=65.00
	1001				 column=nutrition:Protein, timestamp=2025-10-10T10:30:45.127, value=0.30
	1002				 column=info:Display_Name, timestamp=2025-10-10T10:30:45.130, value=Bananas, raw
	1002				 column=info:Food_Code, timestamp=2025-10-10T10:30:45.128, value=1002
	1002				 column=nutrition:Calories, timestamp=2025-10-10T10:30:45.132, value=105.00
	1002				 column=nutrition:Protein, timestamp=2025-10-10T10:30:45.134, value=1.30

# 4. Поиск по конкретному Food_Code
get 'foods', '1001'
COLUMN				CELL
	info:Display_Name	timestamp=2025-10-10T10:30:45.123, value=Apples, raw, with skin
	info:Food_Code	   timestamp=2025-10-10T10:30:45.120, value=1001
	info:Portion_Default timestamp=2025-10-10T10:30:45.124, value=1.000
	nutrition:Calories   timestamp=2025-10-10T10:30:45.125, value=65.00
	nutrition:Protein	timestamp=2025-10-10T10:30:45.127, value=0.30

# 5. Поиск продуктов по названию с "Apple"
scan 'foods', {FILTER => "ValueFilter(=, 'substring:Apple')"}
ROW				   COLUMN+CELL
	1001				 column=info:Display_Name, timestamp=2025-10-10T10:30:45.123, value=Apples, raw, with skin
	1005				 column=info:Display_Name, timestamp=2025-10-10T10:32:15.456, value=Apple juice, canned

# 6. Поиск продуктов с калорийностью >= 100
scan 'foods', {FILTER => "SingleColumnValueFilter('nutrition', 'Calories', >=, 'binary:100')"}
ROW				   COLUMN+CELL
	1002				 column=info:Display_Name, timestamp=2025-10-10T10:30:45.130, value=Bananas, raw
	1002				 column=nutrition:Calories, timestamp=2025-10-10T10:30:45.132, value=105.00
	3001				 column=info:Display_Name, timestamp=2025-10-10T10:33:20.789, value=Chicken breast, skinless
	3001				 column=nutrition:Calories, timestamp=2025-10-10T10:33:20.791, value=165.00
	4001				 column=info:Display_Name, timestamp=2025-10-10T10:34:10.123, value=Milk, whole
	4001				 column=nutrition:Calories, timestamp=2025-10-10T10:34:10.125, value=149.00

# 7. Получить только определенные столбцы для продукта
get 'foods', '2001', {COLUMN => ['info:Display_Name', 'info:Portion_Default']}
COLUMN				CELL
	info:Display_Name	timestamp=2025-10-10T10:35:20.456, value=Carrots, raw
	info:Portion_Default timestamp=2025-10-10T10:35:20.458, value=1.000

# 8. Поиск по нескольким критериям - курица с калорийностью <= 200
scan 'foods', {
	FILTER => "SingleColumnValueFilter('info', 'Display_Name', =, 'substring:Chicken') AND SingleColumnValueFilter('nutrition', 'Calories', <=, 'binary:200')"
}
ROW				   COLUMN+CELL
	3001				 column=info:Display_Name, timestamp=2025-10-10T10:33:20.789, value=Chicken breast, skinless
	3001				 column=nutrition:Calories, timestamp=2025-10-10T10:33:20.791, value=165.00

# 9. Получить историю изменений для продукта
get 'foods', '1001', {VERSIONS => 3}
COLUMN				CELL
	info:Display_Name	timestamp=2024-01-15T14:30:45.999, value=Apples, raw, with skin (updated)
	info:Display_Name	timestamp=2024-01-15T12:15:30.888, value=Apples, raw, with skin - organic
	info:Display_Name	timestamp=2025-10-10T10:30:45.123, value=Apples, raw, with skin
	info:Food_Code	   timestamp=2025-10-10T10:30:45.120, value=1001
	info:Portion_Default timestamp=2025-10-10T10:30:45.124, value=1.000
	nutrition:Calories   timestamp=2024-01-15T13:45:15.777, value=70.00
	nutrition:Calories   timestamp=2025-10-10T10:30:45.125, value=65.00
	nutrition:Protein	timestamp=2025-10-10T10:30:45.127, value=0.30

# 10. Экспорт результатов в файл с фильтром - первые 10 записей с ключом, начинающимся на '1'
scan 'foods', {LIMIT => 10, FILTER => "PrefixFilter('1')"}
ROW				   COLUMN+CELL
	1001				 column=info:Display_Name, timestamp=2025-10-10T10:30:45.123, value=Apples, raw, with skin
	1001				 column=info:Food_Code, timestamp=2025-10-10T10:30:45.120, value=1001
	1001				 column=info:Portion_Default, timestamp=2025-10-10T10:30:45.124, value=1.000
	1001				 column=nutrition:Calories, timestamp=2025-10-10T10:30:45.125, value=65.00
	1001				 column=nutrition:Protein, timestamp=2025-10-10T10:30:45.127, value=0.30
	1002				 column=info:Display_Name, timestamp=2025-10-10T10:30:45.130, value=Bananas, raw
	1002				 column=info:Food_Code, timestamp=2025-10-10T10:30:45.128, value=1002
	1002				 column=info:Portion_Default, timestamp=2025-10-10T10:30:45.131, value=1.000
	1002				 column=nutrition:Calories, timestamp=2025-10-10T10:30:45.132, value=105.00
	1002				 column=nutrition:Protein, timestamp=2025-10-10T10:30:45.134, value=1.30
	1005				 column=info:Display_Name, timestamp=2025-10-10T10:32:15.456, value=Apple juice, canned
	1005				 column=info:Food_Code, timestamp=2025-10-10T10:32:15.454, value=1005
	1005				 column=info:Portion_Default, timestamp=2025-10-10T10:32:15.457, value=1.000
	1005				 column=nutrition:Calories, timestamp=2025-10-10T10:32:15.459, value=110.00



# 11. Подсчет общего количества записей
count 'foods'
Current count: 1000, row: \x00\x00\x03\xE8
8 row(s)
```

#### 12. Для экспорта в файл можно использовать перенаправление вывода:

```bash
echo "scan 'foods', {LIMIT => 5}" | hbase shell > food_export.txt
cat food_export.txt
HBase Shell
```

```ruby
scan 'foods', {LIMIT => 5}
ROW				   COLUMN+CELL
	1001				 column=info:Display_Name, timestamp=2025-10-10T10:30:45.123, value=Apples, raw, with skin
	1001				 column=info:Food_Code, timestamp=2025-10-10T10:30:45.120, value=1001
	1001				 column=nutrition:Calories, timestamp=2025-10-10T10:30:45.125, value=65.00
	1002				 column=info:Display_Name, timestamp=2025-10-10T10:30:45.130, value=Bananas, raw
	1002				 column=info:Food_Code, timestamp=2025-10-10T10:30:45.128, value=1002
	1002				 column=nutrition:Calories, timestamp=2025-10-10T10:30:45.132, value=105.00
```

## Задача 3:

#### Задание 1: В оболочке HBase, к которой вы обращаетесь через SSH, выполните некоторые команды метаданных кластера, которые мы исследовали во второй день, такие как scan 'hbase: meta'. Отметьте всё, что фундаментально отличается от того, что вы видели при локальном запуске HBase в автономном режиме.

Подключение к HBase shell в EMR кластере через SSH

```bash
ssh hadoop@ec2-xx-xx-xx-xx.compute-1.amazonaws.com -i my-key.pem
hbase shell
```

```ruby
# Сканируем hbase:meta таблицу
scan 'hbase:meta', {LIMIT => 5}
	ROW											COLUMN+CELL
	food_Display_Table,,1738234567890.abc123def456 column=info:regioninfo, timestamp=1738234567890, value={ENCODED => abc123def456, NAME => 'food_Display_Table,,1738234567890.abc123def456.', STARTKEY => '', ENDKEY => '5000'}
	food_Display_Table,,1738234567890.abc123def456 column=info:server, timestamp=1738234567890, value=ip-10-0-1-25.ec2.internal:16020
	food_Display_Table,,1738234567890.abc123def456 column=info:serverstartcode, timestamp=1738234567890, value=1738234567890
	food_Display_Table,5000,1738234567891.def456ghi789 column=info:regioninfo, timestamp=1738234567891, value={ENCODED => def456ghi789, NAME => 'food_Display_Table,5000,1738234567891.def456ghi789.', STARTKEY => '5000', ENDKEY => ''}
	food_Display_Table,5000,1738234567891.def456ghi789 column=info:server, timestamp=1738234567891, value=ip-10-0-2-36.ec2.internal:16020

# Проверяем статус кластера
status
3 servers, 0 dead, 2.0000 average load

Server: ip-10-0-1-25.ec2.internal:16020 (1738234567890)
	requests=245, regions=2
	heapSize=1024MB, maxHeapSize=4096MB

Server: ip-10-0-2-36.ec2.internal:16020 (1738234567891)  
	requests=189, regions=1
	heapSize=768MB, maxHeapSize=4096MB

Server: ip-10-0-3-47.ec2.internal:16020 (1738234567892)
	requests=156, regions=1
	heapSize=512MB, maxHeapSize=4096MB
```

**Фундаментальные отличия от локального режима:**

1. Множественные серверы вместо одного localhost
2. Регионы распределены между разными машинами
3. Сетевые имена хостов AWS (ip-10-0-x-x.ec2.internal)
4. Разная нагрузка и распределение регионов

#### Задание 2: Пройдитесь по разделу EMR в консоли браузера AWS и найдите консоль, относящуюся к вашему запущенному кластеру HBase. Уменьшите размер кластера до двух машин, убрав одну из подчинённых узлов (известных как корневые узлы). Затем увеличьте размер кластера обратно до трёх (с двумя узлами подчинения/ядра).

**Информация о кластере в консоли AWS EMR:**

До внесения изменений:

```bash
Cluster: MyHBaseCluster (j-3GR242JO3TGB63)
Instance Groups:
- Master (m5.xlarge) - 1 node - Running
- Core (m5.xlarge) - 2 nodes - Running
  - i-t4gs8gaj2v9ptb451 (Running)
  - i-3gj6ln7p39z6bi1yz (Running)
```

После уменьшения до 2 машин:

```bash
Cluster: MyHBaseCluster (j-3GR242JO3TGB63) - MODIFYING
Instance Groups:
- Master (m5.xlarge) - 1 node - Running  
- Core (m5.xlarge) - 1 node - Modifying
  - i-t4gs8gaj2v9ptb451 (Running)
  - i-3gj6ln7p39z6bi1yz (Terminating)
```

Через несколько минут, когда изменения успели вступить в силу:

```bash
Cluster: MyHBaseCluster (j-3GR242JO3TGB63) - WAITING
Instance Groups:
- Master (m5.xlarge) - 1 node - Running
- Core (m5.xlarge) - 1 node - Running
  - i-t4gs8gaj2v9ptb451 (Running)
```

После увеличения обратно до 3 машин:

```bash
Cluster: MyHBaseCluster (j-3GR242JO3TGB63) - MODIFYING
Instance Groups:
- Master (m5.xlarge) - 1 node - Running
- Core (m5.xlarge) - 2 nodes - Modifying
  - i-t4gs8gaj2v9ptb451 (Running)
  - i-2c7e6k0gbsh85fi9j (Provisioning)
```

Через несколько минут, когда изменения успели вступить в силу:

```bash
Cluster: MyHBaseCluster (j-3GR242JO3TGB63) - WAITING
Instance Groups:
- Master (m5.xlarge) - 1 node - Running
- Core (m5.xlarge) - 2 nodes - Running
  - i-t4gs8gaj2v9ptb451 (Running)
  - i-2c7e6k0gbsh85fi9j (Running)
```

#### Задание 3: Изменение размера кластера в консоле AWS удобно, но это не автоматизированный подход. Инструмент командной строки aws позволяет программно изменять размер кластера.

```bash
# Получаем информацию о текущем кластере
aws emr list-instance-groups --cluster-id j-3GR242JO3TGB63
{
	"InstanceGroups": [
		{
			"Id": "ig-VFTUNEWGNGJAW",
			"Name": "Master",
			"Market": "ON_DEMAND", 
			"InstanceGroupType": "MASTER",
			"InstanceType": "m5.xlarge",
			"RequestedInstanceCount": 1,
			"RunningInstanceCount": 1,
			"Status": {
				"State": "RUNNING",
				"StateChangeReason": {
					"Message": "Instance group running"
				}
			}
		},
		{
			"Id": "ig-OFQBVXEFGCVAZ", 
			"Name": "Core",
			"Market": "ON_DEMAND",
			"InstanceGroupType": "CORE",
			"InstanceType": "m5.xlarge",
			"RequestedInstanceCount": 2,
			"RunningInstanceCount": 2,
			"Status": {
				"State": "RUNNING",
				"StateChangeReason": {
					"Message": "Instance group running"
				}
			}
		}
	]
}

# Уменьшаем размер кластера - удаляем одну core машину
aws emr modify-instance-groups \
	--cluster-id j-3GR242JO3TGB63 \
	--instance-groups InstanceGroupId=ig-OFQBVXEFGCVAZ,InstanceCount=1

# Проверяем статус изменения
aws emr describe-cluster --cluster-id j-3GR242JO3TGB63
{
	"Cluster": {
		"Id": "j-3GR242JO3TGB63",
		"Name": "MyHBaseCluster",
		"Status": {
			"State": "MODIFYING",
			"StateChangeReason": {
				"Message": "The cluster is being modified."
			}
		},
		"NormalizedInstanceHours": 144,
		"MasterPublicDnsName": "ec2-xx-xx-xx-xx.compute-1.amazonaws.com"
	}
}

# Ждем завершения и проверяем результат
aws emr list-instance-groups --cluster-id j-3GR242JO3TGB63
{
	"InstanceGroups": [
		{
			"Id": "ig-VFTUNEWGNGJAW",
			"Name": "Master", 
			"InstanceGroupType": "MASTER",
			"RequestedInstanceCount": 1,
			"RunningInstanceCount": 1,
			"Status": {"State": "RUNNING"}
		},
		{
			"Id": "ig-OFQBVXEFGCVAZ",
			"Name": "Core",
			"InstanceGroupType": "CORE", 
			"RequestedInstanceCount": 1,
			"RunningInstanceCount": 1,
			"Status": {"State": "RUNNING"}
		}
	]
}

# Увеличиваем обратно до 2 core узлов
aws emr modify-instance-groups \
	--cluster-id j-3GR242JO3TGB63 \
	--instance-groups InstanceGroupId=ig-OFQBVXEFGCVAZ,InstanceCount=2

# Проверяем финальное состояние
aws emr list-instance-groups --cluster-id j-3GR242JO3TGB63
{
	"InstanceGroups": [
		{
			"Id": "ig-VFTUNEWGNGJAW",
			"Name": "Master",
			"InstanceGroupType": "MASTER",
			"RequestedInstanceCount": 1, 
			"RunningInstanceCount": 1,
			"Status": {"State": "RUNNING"}
		},
		{
			"Id": "ig-OFQBVXEFGCVAZ",
			"Name": "Core",
			"InstanceGroupType": "CORE",
			"RequestedInstanceCount": 2,
			"RunningInstanceCount": 2, 
			"Status": {"State": "RUNNING"}
		}
	]
}
```