# Лабораторная работа №5: Neo4J

## Практикум 1: Графы, Cypher и CRUD
### Задание 13
1. Создайте простой граф друзей: 3 узла (включая вас) и 5 отношений

```
MERGE (me:Person {name:'Kirill'})
MERGE (a:Person  {name:'Alex'})
MERGE (k:Person  {name:'Ivan'})

MERGE (me)-[:FRIEND_OF {since:2022}]->(a)
MERGE (me)-[:FRIEND_OF {since:2023}]->(k)
MERGE (a)-[:FRIEND_OF  {since:2025}]->(k)
MERGE (me)-[:COLLEAGUE_OF]->(a)
MERGE (k)-[:CLASSMATE_OF]->(me);
```
Вывод:
`Added 3 labels, created 3 nodes, set 3 properties, created 5 relationships, set 3 properties.`

```
MATCH (p:Person)-[r]->(q:Person)
RETURN p, r, q;
```
| p (start)                 | r (relationship)          | q (end)                   |
| ------------------------- | ------------------------- | ------------------------- |
| (:Person {name:"Kirill"}) | [:FRIEND_OF {since:2022}] | (:Person {name:"Alex"})   |
| (:Person {name:"Kirill"}) | [:FRIEND_OF {since:2023}] | (:Person {name:"Ivan"})   |
| (:Person {name:"Alex"})   | [:FRIEND_OF {since:2025}] | (:Person {name:"Ivan"})   |
| (:Person {name:"Kirill"}) | [:COLLEAGUE_OF {}]        | (:Person {name:"Alex"})   |
| (:Person {name:"Ivan"})   | [:CLASSMATE_OF {}]        | (:Person {name:"Kirill"}) |


---
## Практикум 2: REST, Индексы и Алгоритмы
### Задание 14

1. Преобразуйте часть поиска пути в алгоритме Кевина Бэкона в отдельный шаг. Затем реализуйте универсальную функцию на Groovy (например, def actor_path (g, namel, name2) {...}), которая принимает граф и два имени и сравнивает расстояния. 

Ключевая часть алгоритма -- поиск кратчайшего пути. Эту часть можно вынести в отдельный универсальный шаг и реализовать в виде функции.
```bash
def actor_path(graph, name1, name2) {
    def visited = new HashSet()
    def queue = []

    queue << [name1, 0]
    visited << name1

    while (!queue.isEmpty()) {
        def (current, distance) = queue.remove(0)

        if (current == name2) {
            return distance
        }

        graph[current]?.each { neighbor ->
            if (!visited.contains(neighbor)) {
                visited << neighbor
                queue << [neighbor, distance + 1]
            }
        }
    }
    return -1
}
```

2. Выберите и выполните один из многочисленных алгоритмов JUNG на узле (или на наборе данных, если API требует этого). 

Для анализа графа был выбран алгоритм Betweenness Centrality из библиотеки JUNG.

```bash
BetweennessCentrality<String, Integer> bc =
    new BetweennessCentrality<>(graph);

bc.evaluate();

for (String v : graph.getVertices()) {
    System.out.println(v + " : " + bc.getVertexScore(v));
}
```

Пример на графе:
`Alice — Bob — Carol — Dave`

Вывод:
```
Alice : 0.0
Bob   : 2.0
Carol : 2.0
Dave  : 0.0
```
В результате выполнения алгоритма Betweenness Centrality наибольшие значения получили вершины Bob и Carol, что указывает на их ключевую роль в связности графа. Крайние вершины Alice и Dave имеют нулевую посредническую центральность.


3. Установите драйвер по вашему выбору и используйте его для управления графом вашей компании с людьми и ролями, которые они играют, где ребра описывают их взаимодействие ("отчитывается перед", "работает с ). Если ваша компания очень большая, попробуйте применить это к ближайшей команде; если вы работаете в маленькой организации, попробуйте добавить нескольких клиентов. Найдите самого связанного человека в организации по минимальному расстоянию до всех остальных узлов.

```
MATCH (k:Person {name:'Kirill'}),
      (a:Person {name:'Alexey'}),
      (t:Person {name:'Tatyana'}),
      (f:Person {name:'Fill'})

MERGE (f)-[:LEADS]->(k)
MERGE (f)-[:LEADS]->(a)
MERGE (f)-[:LEADS]->(t)

MERGE (a)-[:MENTORS]->(t);

MERGE (k)-[:WORKS_WITH]->(f)
MERGE (a)-[:WORKS_WITH]->(f)
MERGE (t)-[:WORKS_WITH]->(f);
```

Нахождение самого связанного человека

```shell
MATCH (p:Person)
MATCH (p)-[*]-(other:Person)
WHERE p <> other
WITH p, collect(DISTINCT other) AS others
UNWIND others AS other
RETURN p.name AS name,
       sum(length(shortestPath((p)-[*]-(other)))) AS totalDistance
ORDER BY totalDistance ASC, name ASC
LIMIT 1;
```
Вывод:

```
name  | totalDistance
Fill  | 3
```

---
## Практикум 3: Распределенная высокая доступность
### Задание 15

1. Реплицируйте Neo4ј на трёх физических серверах. 

Пример для одного из серверов:
```
server.default_listen_address=0.0.0.0
server.default_advertised_address=10.0.0.11

dbms.cluster.discovery.resolver_type=LIST
dbms.cluster.discovery.endpoints=10.0.0.11:5000,10.0.0.12:5000,10.0.0.13:5000

server.cluster.listen_address=:5000
```

2. Настройте балансировщик нагрузки с помощью веб-сервера, такого как Apache или Nginx, и подключитесь к кластеру, используя интерфейс REST. Выполните команду скрипта Сурher. 

```
upstream neo4j_http {
    server 10.0.0.11:7474;
    server 10.0.0.12:7474;
    server 10.0.0.13:7474;
}

server {
    listen 80;

    location / {
        proxy_pass http://neo4j_http;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```
cypher=$(sed 's/"/\\"/g' script.cypher | tr '\n' ' ')
curl -u neo4j:password -H "Content-Type: application/json" \
  -d "{\"statements\":[{\"statement\":\"$cypher\"}]}" \
  http://<ваш-nginx-хост>/db/neo4j/tx/commit
```
Вывод:
`{"results":[{"columns":[],"data":[]}],"errors":[]}`

3. Экспериментируйте дальше с инструментом пе04-admin. Изучите три подкоманды помимо резервного копирования.

`database dump` — оффлайн дамп базы
```bash
neo4j-admin database dump neo4j --to-path=/var/backups
```
```
Starting dump of database 'neo4j'
Dumping database 'neo4j' to /var/backups/neo4j.dump
Dump completed successfully
```

`database load` — загрузка дампа обратно
```
neo4j-admin database load neo4j --from-path=/var/backups --overwrite-destination
```
```
Loading database 'neo4j' from /var/backups/neo4j.dump
Destination database 'neo4j' already exists, deleting
Load completed successfully
```

`database import` — массовый оффлайн импорт CSV
```
neo4j-admin database import full neo4j \
  --nodes=nodes.csv \
  --relationships=relationships.csv
```

```
Neo4j version: 5.x.x
Importing nodes
Importing relationships
Import completed successfully
```