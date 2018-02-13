# VUFS specification v0.5 #


## Block of data from local file (Block) ##

Block it is elementary unity in ariADDna storage. Block contain local file content of 0-5МB parts.
On cloud resources blocks save on path:

```bash
 <root of storage>/ariaddna-storage/<file uuid>/<block uuid>.dat
```

Block has nex fields:

* version - type: string
* block uuid - type: string
* block number - type: long
* file uuid - type: string
* payload - type: byte[]
* timestamp - type: long
* size - type: long

version - version for format of block, template: 

```text
<release version>.<major version>.<minor version>
```

the first version 0.0.0

- release version - increment when build new codebase with large changes (it changes can crash backward compatibility) examples: change format, deprecated features.
- major version   - increment when build new codebase with large changes (it changes can't crash backward compatibility) example: bugfix.
- minor version   - increment when build new codebase with large changes (it changes can crash backward compatibility) examples: refactoring, add features in release.

block uuid - UUID ID of block (the block uuid is part of blocks name, duplicate in this field for protect to rename file on cloud)
		when we detect rename we run grab files in directory process and restore correct name of file.
        UUID it's: hash(block payload + file uuid), VUFS work as CopyOnWrite filesystem, then all blocks will be immutable. CoW helping make fast snapshot. 
		Blocks can't delete from cloud resource if this block include to any snapshot.
        Also this hash (contain in UUID) use for error control in payload. But restore of payload work over resource allocation strategy on cloud resources. 

For calculate hash block need use fast algorithm.
Variant hash algorithm: (need investigation what more performance and collision effect)
- xxHash (https://cyan4973.github.io/xxHash/) (have info about mass collision)
- Murmur3F (https://github.com/greenrobot/essentials/blob/master/java-essentials/src/main/java/org/greenrobot/essentials/hash/Murmur3F.java)
  https://ipfs.io/ipfs/QmXoypizjW3WknFiJnKLwHCnL72vedxjQkDDP1mXWo6uco/wiki/MurmurHash.html

file uuid - uuid of file in VUFS (it's uuid equals name directory where save block files on cloud resources) include of this block, use for restore the name of file directory (case rename directory contain blocks files on cloud resource).
If we detect rename directory we run grab files in directory (if structure metafile in metatable is corrupt) and set as name directory most common value.

block number - sequence number block of file, the first number is 0.

payload - contain local file content of 0-5МB parts.

timestamp - timestamp write/modify block on VUFS.
size - size of filed "payload".

Block save on disk or cloud use serialization for class Block.
Variant serialization algorithm: (need investigation what more performance)
- FAST: https://github.com/RuedigerMoeller/fast-serialization
- Krio: https://blog.hazelcast.com/kryo-serializer/, https://github.com/EsotericSoftware/kryo#quickstart.


## Метафайл (Metafile) ##

Метафайл это по факту одна из вершин ациклического графа и на локальной файловой системе метаблоки это файлы или директории, физически представленного как струкрура:

* version 		        тип string
* file uuid             тип string
* parrent file uuid     тип string
* child files uuid []   тип set<string>
* blocks uuid []        тип list<string>
* acl			        (в версии выше 1.1)
* properties			тип map<string,string>
* allocate strategy		тип enum
* blocks allocate [] 	тип map<block uuid, cloud uuid>

version - version for format of Metafile, template: 

```text
<release version>.<major version>.<minor version>
```

file uuid           - uuid файла в VUFS глобален для сети ariADDna
parrent file uuid   - uuid родительской директории
child files uuid [] - множество uuid файлов принадлежащих директории
blocks uuid []      - упорядоченный массив uuid блоков данных, порядок блоков всегда соответствует их block number
acl                 - Access Control List в версии 1 отсутствует и создает по умолчанию от текущего пользователя
properties          - Свойства файла/директории (время создания, модификации, ...), пока просто map<string,string>
allocate strategy	- стратегия распределения блоков файла по доступным облакам, наследуется от родительской директории.
					  Стратегии распределния пользователь может выдрать только для директорий находящихся в корне VUFS.
					  Далее по дереву директории происходит наследование значения этого свойства.
blocks allocate [] 	- карта расположения блоков на облачных ресурсах (см ConcurrentHashMap<block uuid, cloud uuid>)

## Таблица метаданных (Metatable) ##

Таблица метаданных это ядро VUFS, она эмулирует в себе ациклический граф.
таблиц метаданных может быть неогранниченное число (конфигурируемы параметр: max количество snapshot + 1) для каждого пользователя.
Только одна таблица в данный момент времени может быть основной.
Физически Metatable это Copy-On-Write структура содержащая множество метафайлов.

Структура Metatable:

* version		            тип string
* type			            тип enum
* metafiles uuid []	        тип set<string>
* last update timestamp     тип long

version - version for format of Metatable, template: 

```text
<release version>.<major version>.<minor version>
```

type		      	  - признак типа metatable, может принимать значения master или snapshot
metafiles uuid []     - неупорядоченное множество метафайлов, это Copy-On-Write структура (см CopyOnWriteArraySet<Metafile> в JDK)
last update timestamp - время последнего обновления данных в metatable

Чтобы сделать snapshot нам достаточно взять итератор от metafiles uuid [] и сохранить его как отдельную metatable. 
А last update timestamp будет для snapshot временем его создания. Все metatable с типом snapshot должны быть доступны только в режиме read-only.

Все metatable переодически синхронизируется по всем устройствам пользователя и серверам ariADDna, тем самым обеспечивая её отказоустойчивость.

Планируем начиная с версии 1.1 включить поддержку бекапа metatable по p2p. А примерно с версии 1.2 p2p передачу файлов. 
Устройства держат коннект p2p используя системную файловую БД на облачных провайдерах. В случае недоступности серверов ariADDna мастер 
metatable выбирается та, которая содержит наибольший last update timestamp.


## Системная файловая БД ##

Планируем начиная с версии 1.1 только бекап master metatable

SQLite БД используемая в системных целях, например для нахождения всех активных устройств пользователя для установления p2p соединения.
Блок храниться по пути <root of storage>/ariaddna-storage/.ariaddna-system/system.db

Структура БД:
* Таблица version
* Таблица devices
	- device uuid
	- ip addr v4
	- ip addr v6
	- port (открытый порт, который слушает клиент. Если клиент за NAT коннект не пройдет. Можно подумать в сторону STUN или DHT)
	- last active timestamp

Во время работы устройства клиента переодически обновляют запись last active timestamp текущим EPOCH timestamp.
Подумать: О механизм проверки записи.(перемещать в папк лок для блокировки?)
Возможно использовать SaaS решение например, аналог Firebase или посмотреть в сторону служебной p2p сети.


## Генерация uuid ##

В сети ariADDna каждый блок и файл или директория имеют глобальные UUID. Такая организация позволит легко предоставлять совместный доступ участникам сети.
Однако пользователь и их устройства имеют обычные UUID.

Распределенная генерация UUID, стандартный класс Java UUID (проверить на коллизии).














[[img/storage_manager/Save_User_in_system_DB.png]]