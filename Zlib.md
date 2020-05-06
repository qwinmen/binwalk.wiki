* После экстракта .bin контейнера можем увидеть файлы:

![afterExtract.PNG](https://github.com/qwinmen/binwalk/blob/master/pictures/zlib/afterExtract.PNG)

Например, видно два файла с именами F1826c и F1826C.zlib. Распаковав файл F1826C.zlib получим ровно то же содержимое, которое содержит файл F1826c. Как выглядит файл до и после:

![compareTwoFiles.PNG](https://github.com/qwinmen/binwalk/blob/master/pictures/zlib/compareTwoFiles.PNG)

* Распаковать можно и вручную. Например, используя файл [zlibExpander.py](https://github.com/qwinmen/binwalk/blob/master/zlib/zlibExpander.py) и команду 

`python zlibExpander.py --targetFile=F1826C.zlib`

![zlibDecompressExample.PNG](https://github.com/qwinmen/binwalk/blob/master/pictures/zlib/zlibDecompressExample.PNG)

Получим файл F1826C.zlib-decompressed, он содержит тот же результат, что и файл F1826c, вся разница только в том, кто распаковывал (ты .py скриптом или сам binwalk).

![resultExample.PNG](https://github.com/qwinmen/binwalk/blob/master/pictures/zlib/resultExample.PNG)