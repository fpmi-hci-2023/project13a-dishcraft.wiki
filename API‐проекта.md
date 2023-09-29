## API-проекта

### Recipes API
Рецепты – это, то как Вы получаете пошаговую информацию по приготовлению блюда. Используйте Recipes API, чтобы управлять рецептами.

#### Recipes Endpoints

Тип запроса | Запрос | Описание
-- | -- | --
POST | /recipes | Добавить новый рецепт
GET | /recipes | Получить все рецепты
GET | /recipes/{recipe_id} | Получить рецепт по его recipe_id
GET | /recipes/{recipe_id}/image | Получить изображение блюда
GET | /recipes/{recipes_id}/steps | Получить пошаговый рецепт для рецепта
GET | /recipes/{recipe_id}/steps/{step_id} | Получить информацию о шаге step_id рецепта recipes_id
GET | /recipes/{recipe_id}/steps/{step_id}/image | Получить изображение для шага step_id рецепта recipes_id
GET | /recipes/{recipe_id}/products | Получить информацию об используемых продуктах
PATCH | /recipes/{recipe_id} | Изменить существующий рецепт по его recipe_id
DELETE | /recipes/{recipe_id} | Удалить рецепт по его recipe_id
GET | /recipes/{recipe_id}/nutritional_value | Рассчитать калории, белки, жиры, углеводы
POST | /recipes/{recipe_id}/ratings | Добавить оценку на рецепт
GET | /recipes/{recipe_id}/ratings | Получить все оценки на рецепт
GET | /recipes/{recipe_id}/ratings/total | Получить общий рейтинг на рецепт
GET | /recipes/{recipe_id}/ratings/{rating_id} | Получить оценку по его rating_id на рецепт
PATCH | /recipes/{recipe_id}/ratings/{rating_id} | Изменить оценку по его rating_id на рецепт
DELETE | /recipes/{recipe_id}/ratings/{rating_id} | Удалить оценку по его rating_id на рецепт
POST | /recipes/{recipe_id}/comments | Добавить комментарий на рецепт
GET | /recipes/{recipe_id}/comments | Получить все комментарии на рецепт
GET | /recipes/{recipe_id}/comments/{comment_id} | Получить комментарий по его comment_id на рецепт
PATCH | /recipes/{recipe_id}/comments/{comment_id} | Изменить комментарий по его comment_id на рецепт
DELETE | /recipes/{recipe_id}/comments/{comment_id} | Удалить комментарий по его comment_id на рецепт

**Общие параметры пути**  
**recipe_id**          Идентификационный номер рецепта
#### Requests
**POST /recipes**  
Добавить новый рецепт

**Параметры тела запроса**

Параметр тела запроса | (Не)обязательно | Описание | Тип данных
-- | -- | -- | --
recipe_body | Required | Тело, содержащее информацию о рецепте | JSON
---------------------------------------------------------------------
**GET /recipies**  
Получить все рецепты 
 
**Параметры строки запроса**  
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-4fce3cff-7fff-f98d-52da-fc939a715185"><div dir="ltr" style="margin-left:0pt;" align="left">

Параметр строки запроса | (Не)обязательно | Описание | Тип данных
-- | -- | -- | --
cooking_time | Optional | Время, которое требует приготовление блюда | String
calories | Optional | Калории на 100г | String
products_id | Optional | Продукты, входящие в рецепт | Array[Integer]
recipe_name | Optional | Название рецепта | String

</div></b><!--EndFragment-->
</body>
</html>

---------------------------------------------------------------------
