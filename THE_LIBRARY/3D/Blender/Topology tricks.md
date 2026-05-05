# Схемы преобразования (3-1 or 1-2-4-5-6) 

## Наглядные быстрые 3-1    4-1   1-2-4-5-6 
Diamond quad  3 edges into 1
![[Pasted image 20260425072324.png]]


4 to 1
![[Pasted image 20260425100643.png]]


1 to 6

![[Pasted image 20260426141849.png]]


## Подробные

### 2 to 1
![[Pasted image 20260428080641.png]]


1 решение
![[Pasted image 20260428075931.png]]
соединяем 3 вершины - J
![[Pasted image 20260428075958.png]]
удаляем лишние ребра ctrl x
![[Pasted image 20260428080257.png]]
![[Pasted image 20260428080321.png]]

2 решение
Берем вершину
![[Pasted image 20260428080410.png]]
GG - и в сторону пока не смёрджится
![[Pasted image 20260428080432.png]]
удаляем лишнее
![[Pasted image 20260428080445.png]]
![[Pasted image 20260428080454.png]]


### 3 to 1

![[Pasted image 20260428080809.png]]
RMB - subdivide
и вот эти ребра мерджим в стороны - GG - и в сторону
![[Pasted image 20260428080929.png]] 
![[Pasted image 20260428080952.png]]

### 4 to 1

![[Pasted image 20260428081109.png]]
мерджим вершины
![[Pasted image 20260428081028.png]]
удаляем ребра
![[Pasted image 20260428081054.png]]
ctrl x
![[Pasted image 20260428081128.png]]  
ребра мёрджим
![[Pasted image 20260428081225.png]]
![[Pasted image 20260428081236.png]]
делаем разрез - J
![[Pasted image 20260428081258.png]]
удаляем лишнее
![[Pasted image 20260428081324.png]]
![[Pasted image 20260428081332.png]]

### 4 to 2

![[Pasted image 20260428081401.png]]
мёрджим ребра
![[Pasted image 20260428081429.png]]
удаляем лишние ребра
![[Pasted image 20260428081459.png]]
![[Pasted image 20260428081518.png]]



2 способ

![[Pasted image 20260428081537.png]]
приподняли - соединили J - вертикальную удалили
![[Pasted image 20260428081550.png]]
и зеркально ребра мерджим в центр
![[Pasted image 20260428081703.png]]
![[Pasted image 20260428081714.png]]

### 5 to 1

![[Pasted image 20260428081735.png]]
![[Pasted image 20260428083908.png]]
RMB - subdivide
![[Pasted image 20260428083955.png]]
нижние вершины мёрджим в стороны
![[Pasted image 20260428084014.png]]
![[Pasted image 20260428084023.png]]
мёрджим ребра наружу
![[Pasted image 20260428084043.png]]
и внутренние два тоже
![[Pasted image 20260428084127.png]]
удаляем лишние ребра
![[Pasted image 20260428084155.png]]
![[Pasted image 20260428084205.png]]

### 5 to 3

![[Pasted image 20260428084232.png]]
RMB - subdivide - и мёрджим нижние в стороны
![[Pasted image 20260428084313.png]]
эти в центр
![[Pasted image 20260428084332.png]]

![[Pasted image 20260428084344.png]]

Выравнивание - выделяем ребра
![[Pasted image 20260428084411.png]]
loop tools - space
![[Pasted image 20260428084428.png]]

### 16 to 8

![[Pasted image 20260428084532.png]]

берем 16 угольник и делаем incet
![[Pasted image 20260428084617.png]]
еще раз incet - и соединяем - J
![[Pasted image 20260428084655.png]]
удаляем лишние ребра
![[Pasted image 20260428084713.png]]
Выделяем вершины - с центральной последней и в ней же мёрджим - M - at last - и к остальным - shift R
![[Pasted image 20260428084745.png]]
![[Pasted image 20260428084821.png]]

![[Pasted image 20260428084834.png]]

### 8 to 16

Circle (8) - scale

![[Pasted image 20260428084922.png]]
F - Incet - Incet
![[Pasted image 20260428084949.png]]
RMB - subdivide
loop tools - circle
![[Pasted image 20260428085021.png]]
соединяем J вершины следующим образом
![[Pasted image 20260428085050.png]]
Удаляем лишние ребра
![[Pasted image 20260428085112.png]]
снять галочку dissolve vertices !!!
![[Pasted image 20260428085156.png]]
Incet - и удаляем центральный полигон
![[Pasted image 20260428085217.png]]





# Один Треугольник
![[Pasted image 20260426184154.png]]

Выделяем edges loop'а который он формирует и через G-G мёрджим вниз
либо можно нижний loop также наверх смёрджить

либо можно прорезать loop до конца, а ребро треульника удалить
![[Pasted image 20260426184417.png]]
Либо выбрать edge ring  через ctrl alt click  - потом M- collapse
![[Pasted image 20260426184603.png]]
![[Pasted image 20260426184543.png]]
Либо выбираем сверху так же edge rings - RMB - subvdivide
![[Pasted image 20260426184740.png]]
![[Pasted image 20260426184750.png]]
G - z и подтягиваем точку до уровня loop'a
![[Pasted image 20260426184827.png]]
также можно и снизу
![[Pasted image 20260426184857.png]]

# решение задач Два треугольника  и  N-gon'ы
## Задача 1 (один треугольник)
тут просто убирается ребро через ctrl + x
![[Pasted image 20260426185034.png]]
![[Pasted image 20260426185120.png]]


## Задача 2 два треугольника бабочка
![[Pasted image 20260426185149.png]]

Первый способ = выделить верхние вершины - J (oin), и убрать верхние ребра "бабочки" - аналогично можно и через низ
![[Pasted image 20260426185329.png]]
также можно просто сколлапсить edge ring (2 edge loop) в точку бабочки, если можем трогать эту геометрию  ctrl alt LMB- выбираем слева - дожимаем shift и еще раз клик справа
![[Pasted image 20260426185635.png]]
M - Collapse
![[Pasted image 20260426185655.png]]

также можно через Incet
выбираем квады
![[Pasted image 20260426185805.png]]
делаем incet
![[Pasted image 20260426185834.png]]
M - at center
![[Pasted image 20260426185856.png]]
и удаляем лишние ребра
![[Pasted image 20260426185919.png]]
ctrl x
![[Pasted image 20260426185933.png]]
аналогично можно снизу


Также можно просто выделить и удалить(x f) все faces в этой области и залить через face - grid fill  (выделить ребра контура)
![[Pasted image 20260426190105.png]]
![[Pasted image 20260426190201.png]]
face-grid fill
![[Pasted image 20260426190221.png]]

## Задача 3 два треугольника на расстоянии
![[Pasted image 20260426190234.png]]

можно выделить 2 ребра и сделать bevel через ctrl + b
![[Pasted image 20260426190446.png]]
![[Pasted image 20260426190457.png]]
и лишние ребра удалить ctrl b
![[Pasted image 20260426190526.png]]
![[Pasted image 20260426190537.png]]
так же можно как и раньше прорезать вверху через J и удалить лишние ребра
![[Pasted image 20260426190634.png]]
![[Pasted image 20260426190643.png]]
![[Pasted image 20260426190657.png]]
аналогично снизу

Либо выбрать через ctrl alt LMB + shift ctrl alt LMB в режиме выделения edges - M - collapse
![[Pasted image 20260426190855.png]]
![[Pasted image 20260426190900.png]]

## Задача 4  обратные треугольники

 ![[Pasted image 20260426190937.png]]

первое решение - коллапс центра
ctrl alt LMB - m - collapse
![[Pasted image 20260426191009.png]]

второе - bevel
![[Pasted image 20260426191047.png]]
ctrl b
![[Pasted image 20260426191107.png]]
ctrl x
![[Pasted image 20260426191128.png]]
![[Pasted image 20260426191149.png]]


subdivide method

ctrl alt LMB
![[Pasted image 20260426191259.png]]
RMB - subdivide
![[Pasted image 20260426191319.png]]
выделяем центральные вершины по краям s + x (ось) и делаем kite
![[Pasted image 20260426191405.png]]

4 - выделяем edge rings
![[Pasted image 20260426191513.png]]
RMB - subdivide
и вершины через g + z (ось) опускаем
![[Pasted image 20260426191537.png]]
аналогично с другой стороны

5 решение 
выделяем полигоны
![[Pasted image 20260426191653.png]]
ctrl + t  (треангуляция полигонов)
![[Pasted image 20260426191733.png]]
и удаляем лишние ребра (3 вертикальных) - ctrl + x
![[Pasted image 20260426191802.png]]

## Задача 5 - разнонаправленные треугольники

![[Pasted image 20260426191905.png]]

Решение 1 - выделяем полигоны по букве Г и ctrl + t
![[Pasted image 20260426192206.png]]
	далее выделяем ребро и вращаем чререз RMB - rotate edge CW
![[Pasted image 20260426192240.png]]
![[Pasted image 20260426192308.png]]
удаляем лишние ребра ctrl + x
![[Pasted image 20260426192338.png]]
![[Pasted image 20260426192346.png]]
выбираем вершины с 180 углами и скейлим (растягиваем) по соответствующей оси s + z (ось) или если вершина одна - g + x
![[Pasted image 20260426192513.png]]

## Задача 6 - N-gons 5-6

![[Pasted image 20260426192539.png]]
делаем треугольник и уже треугольник убирать умеем
![[Pasted image 20260428065455.png]]



6-угольник
![[Pasted image 20260428065728.png]]
1 решение - можно разрезать пополам на 2 квада
![[Pasted image 20260428065802.png]]


2 решение - делаем 2 треугольника и решаем их как раньше
![[Pasted image 20260428070104.png]]

3 решение - создание потока полигонов
![[Pasted image 20260428070726.png]]
![[Pasted image 20260428071944.png]]
4 решение 
incet - M - at center
![[Pasted image 20260428072030.png]]
![[Pasted image 20260428072047.png]]
![[Pasted image 20260428072109.png]]

5 решение - сделать дырку и схлопнуть
![[Pasted image 20260428072143.png]]
![[Pasted image 20260428072151.png]]
S x (ось) 0
![[Pasted image 20260428072230.png]]
работает с плоским шестиугольным полигоном


6 решение
Выделить полигон - face - poke face (делает из вершин полигона ребра к точке центра полигона)
![[Pasted image 20260428072441.png]]
и удаляем лишние
![[Pasted image 20260428072454.png]]


7 решение
Также можно удалить полигон - выделить контур - face - grid fill
![[Pasted image 20260428072546.png]]


## Задача 7 - 7-угольник

![[Pasted image 20260428072643.png]]

1 решение - соединить J
![[Pasted image 20260428072710.png]]
![[Pasted image 20260428072724.png]]
и получается треугольник который умеем решать






## Задача 8 - 8-угольник
![[Pasted image 20260428072847.png]]

1 решение
выделить полигон - face - poke faces
![[Pasted image 20260428072920.png]]
и удалить лишние ребра - ctrl + x
![[Pasted image 20260428072945.png]]


2 решение - удалить полигон, выделить контур через alt + LMB - face - grid fill
![[Pasted image 20260428073047.png]]







## Задача 9 - 9-угольник
![[Pasted image 20260428073121.png]]

1 решение
выделяем полигон - face - poke faces
![[Pasted image 20260428073146.png]]
удалив лишние ребра
![[Pasted image 20260428073210.png]]
получим треугольник
![[Pasted image 20260428073222.png]]

## Задача 10 - 10-угольник

![[Pasted image 20260428073300.png]]

1 решение
можно соединить противоположные точки через J
![[Pasted image 20260428073332.png]]

2 решение
удалить полигон и залить выделенный контур через face - grid fill
![[Pasted image 20260428073429.png]]

## Задача 11 - 24-угольник
![[Pasted image 20260428073458.png]]
удалить полигон - выделить контур - face - grid fill
![[Pasted image 20260428073539.png]]

# Rotate Edge

## База
Rotate Edge - инструмент который позволяет менять направление потока полигонов - edge loop

через  alt + LMB - можно выделить поток полигонов в режиме edit mode - face mode
и выделив ребро можно его повернуть изменив поток полигонов "повернув" его
![[Pasted image 20260428074014.png]]

![[Pasted image 20260428074028.png]]
RMB - Rotate edge CW 
немного растянуть вершины для красоты
![[Pasted image 20260428074106.png]]
теперь поток полигонов выглядит так
![[Pasted image 20260428074123.png]]

Также можно дальше поворачивать через shift + R


## вот такую задачу можно решить через поворот ребра (2 tris)
![[Pasted image 20260428074248.png]]
![[Pasted image 20260428074322.png]]
ctrl + R 
![[Pasted image 20260428074349.png]]

и треугольники становятся квадами
![[Pasted image 20260428074419.png]]



Также можно другое ребро повернуть


![[Pasted image 20260428074521.png]]
![[Pasted image 20260428074508.png]]shift + R
![[Pasted image 20260428074547.png]]
ctrl + R
![[Pasted image 20260428074613.png]]

## tris after 7-gon

![[Pasted image 20260428074707.png]]
rotate edge CW
![[Pasted image 20260428074830.png]]
в режиме ребер - выбираем кольцо ребер ctrl + alt + LMB - M - collapse
![[Pasted image 20260428074920.png]]
![[Pasted image 20260428074946.png]]

## 2 tris same loop

![[Pasted image 20260428075327.png]]

1 способ
выделяем ребро 
![[Pasted image 20260428075410.png]]
RMB - Rotate edge CW
![[Pasted image 20260428075421.png]]
shift R
![[Pasted image 20260428075455.png]]
удалить лишнее ребро
![[Pasted image 20260428075519.png]]
![[Pasted image 20260428075537.png]]

2 способ аналогичный зеркальный
![[Pasted image 20260428075622.png]]
rotate edge CW
![[Pasted image 20260428075637.png]]
shift R
![[Pasted image 20260428075646.png]]
del edge - ctrl X
![[Pasted image 20260428075653.png]]


## Практические примеры наглядные edge rotation

### Face loop redirection fix
![[Pasted image 20260428085645.png]]
![[Pasted image 20260428085659.png]]
находим паттерн и мёрджим в самом важном месте (луп анимации рта)
![[Pasted image 20260428085858.png]]
получаем
![[Pasted image 20260428085923.png]]
диззолвим ребра чтобы упростить позицию
![[Pasted image 20260428085955.png]]
ищем паттерны и соединяем
![[Pasted image 20260428090033.png]]
![[Pasted image 20260428090043.png]]
выбираем edge loop - RMB edit edge flow ??
![[Pasted image 20260428090158.png]]





# Выравнивание сетки

## tips and tricks
Можно с привязкой по точкам выравнивать (snap mode - vertices)


## само выравнивание

![[Pasted image 20260428075022.png]]
S x 0
![[Pasted image 20260428075040.png]]
loop tools - space
![[Pasted image 20260428075056.png]]
выдеить можно через ctrl - от одной вершины до другой все вершины
![[Pasted image 20260428075138.png]]
sx0 - loop tools - space
![[Pasted image 20260428075158.png]]
sx0 - loop tools - space
![[Pasted image 20260428075211.png]]


# grid fill retopologize 4.5 LTS blender

![[Pasted image 20260501072551.png]]
![[Pasted image 20260501072557.png]]
