

---
Поворот на 90 градусов - соединить трубы

```
2 цилиндра соединены в один объект

выделить edge loops

Right click - Bridge edge loops
number of cuts
smoothness

```


---
(1/3) прикрепить объект прямо на меш

```
убедиться что origin находится на дне объекта

alt Left click - выделить edge loop
Shift + S - snap cursor to selected

Object mode - Object - set origin - Origin to 3d cursor
вверху Snap options - выбираем белый квадрат (face) + align rotation to target - check

G - берем предмет - держим ctrl - и можно выбрать место куда "прилипнет"
```
---
(2/3) Как замерджить теперь  выступающие углы

```
select outer faces - те что хотим присобачить к основному меше
зеленая кнопка справа - vertex options
create new vertex group (name = magnet) -> assign

Object mode - modifiers - shrinkwrap
target = main object
vertex group (magnet)

гоотово - должно прилипнуть
```
---
(3/3) Data transfer - Normals - починить некрасивости соединения
```
выбрать присобаченный объект
добавить модификатор Data transfer

source - main object

face corner data - check
custom normals - mapping - Nearest face interpolated

выбрать еще vertex group чтобы применилось только на гибкую часть а не на весь вторичный объект

перенести на несколько одинаковых объектов
Shift+select all items and THEN тот на который добавили data transfer - открываем контекстное меню модификатора data transfer - и copy to selected


```
---
blender image on a plane to trace geometry
```
Альтернатива - Shift+a  - image - reference - in object mode


плоскость

shift a - mesh - plane

R (otate) X  90

выделить плоскость - вкладка материала (красный шар) - new

перейти в shading - shift A - texture - image texture

в ноде выбрать open и открыть изображение

color --> base color

перейти на вид с освещением чтобы было видно текстуру

ну и отскейлить по пропорциям саму плоскость после чего дупликат сделать и развернуть на 90 градусов и заменить текстуру видом сбоку



Перенести точку в 000 - N - и вбить нули

Сбросить курсор - shift C

Если перенести в курсор - Shift S   Selection to cursor
```
---

```

```

```

```
---

```

```
---

```

```
---

```

```
---

```

```
---

```

```
---

```

```
---

```

```
---

```

```
---

```

```
---

