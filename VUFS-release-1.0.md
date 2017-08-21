Virtual Union Filesystem release version 1.0.

_Пока пишем по-русски_

## Термины и определения
### Виртуальная файловая система (далее VUFS)
VUFS в проекте ariADDna является уровнем абстракции поверх файловой системы устройства пользователя и внешних облачных сервисов хранения данных. Главная задача VUFS - это обеспечение единообразного доступа к виртуальным файлам. Хранение данных в задачи не входит.
### Виртуальный файл / мастер-файл
Главная структурная единица, которой оперирует VUFS. По существу представляет собой файл, содержащий в себе метаданные: атрибуты файла пользователя, данные о чанках, на которые поделен пользовательский файл, в том числе ссылки на места их хранения.
### Чанк (Chunk)
Прежде, чем начнется загрузка файла пользователя на внешнее облако, файл пользователя делится на множество фрагментов существенно меньшего размера. Каждый из них называется чанком. Каждый отедльно взятый чанк выглядит как самостоятельный файл, однако, его невозможно однозначно интерпретировать, поскольку это всего лишь последовательность байтов определенной длинны, считанная из файла пользователя. Считывание выполняется начиная с некоторой позиции, которая определяется согласно алгоритму разеделения файла на чанки.

_Примечание: в первом релизе размер чанка строго фиксирован и принят равным 5 242 880 байт (5 Мб)._

### Корень VUFS
### Абсолютный/полный путь от корня VUFS
### Абсолютный/полный физический путь
### Абсолютный/полный локальный путь
### Файл пользователя
Специально организованная структура данных в памяти компьютера, имеющая свое наименование и атрибуты. В контексте VUFS файл может быть двух типов: **файл**, как структура данных определенного типа, и **папка**, как файл, который группирует однотипные/разнотипные структуры данных.
### Свойства/Атрибуты файла пользователя
Определенные параметры, характеризующие файл пользователя и помогающие человеку идентифицировать его. Эти параметры которые необходимо сохранять, передавать и отслеживать. Их список приводится ниже:
- дата и время создания
- дата и время модификации
- размер
- тип
- ? 

## Сценарии взаимодейстия клиента ariADDna с локальным устройством пользователя и внешними облаками

### Functional requirements
* F10-1 VUFS Snapshot Manager get last VUFS snapshot from server.
* F10-2 VUFS Snapshot Manager make diff for changes on local storage.
* F10-3 File Splitter Service split file on some parts. Part size is 5Mb.
* F10-4 VUFS Synchronization service contains snapshot VUFS in runtime.
* F10-5 VUFS Snapshot is graph. Nodes of graph is files. 
* F10-6 VUFS Folder is special files contains files set, filesystem property for this folder and VUFS property.
* F10-7 VUFS Files is set of parts and filesystem property. Each part can save on some cloud. Each part can have duplicate copy on other cloud if user set "mirror" or "high availability" space allocate strategy.
* F10-8 VUFS support "union" space allocate strategy, all space union to one virtual space without backup, files have one copy.
* F10-9 VUFS support "mirror" space allocate strategy, all space union to one virtual space with backup (1/N raw space, by default 1/2), auto backup one cloud to other cloud, files have two or more copy.
* F10-10 VUFS support "high availability" space allocate strategy, all space union to one virtual space with backup (1/N raw space, by default 1/3), files have two or more copy, files copies are distributed across all available clouds (it looks like a RAID-5 :)).
* F10-11 VUFS Synchronization service get notification about changes file set on clouds from Cloud Synchronization Service.
* F10-12 VUFS Synchronization service call push notification about change VUFS snapshot.
* F10-13 VUFS Synchronization service make diff for VUFS snapshot for send changes to client.
* F10-14 Allocated Storage Service get from cloud availability space
* F10-15 Allocated Storage Service make response for clients about target for save each file parts (base on allocate strategy for folder contains this file).
* F10-16 Balancer Service make clouds health-check for monitoring availability.
* F10-17 Balancer Service base on clouds health-check and clients statistics make response for client about target cloud.
* F10-18 Balancer Service initiate relocate files parts if needed. (For example if one of N cloud is not available, but we have copy of part contains on not available cloud.)