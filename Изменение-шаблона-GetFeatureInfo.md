* [Официальная документация по GetFeatureInfo](https://docs.geoserver.org/stable/en/user/tutorials/GetFeatureInfo/html.html)
* [Официальная документация по языку шаблонизатора Freemarker](https://freemarker.apache.org/docs/index.html)
* [Песочница для тестирования работы шаблона](https://try.freemarker.apache.org/)

1. Открываем с помощью текстового редактора или создаем файл `content.ftl`

2. Меняем / создаем содержимое:

```freemarker
<div class="container">
    <table class="featureInfo table">
        <caption><h3>${type.name}</h3></caption>
        <tbody>
          <#list 0..type.attributes?size-1 as i>
           <#if !type.attributes[i].isGeometry && type.attributes[i].name != "db2gse_st_area_shape_" && type.attributes[i].name != "db2gse_sdelength_shape_">
             <tr>
              <th>${type.attributes[i?index].name?replace("_", " ", "i")?cap_first}</th>
                <#list features as feature>
                  <td>${feature.attributes[i?index].value}</td>
                </#list>
             </tr>
           </#if>
          </#list>
        </tbody>
    </table>
</div>
<br/>
```

```css
/* Контейнер */
.container {
    width: 100%;
    overflow-x: scroll;
    scrollbar-width: thin;
    scrollbar-color: #e2e8f0 #f8fafc;
}

/* Общие для всей таблицы */
.featureInfo.table {
    font-family: sans-serif;
    color: #0f172a;
    font-size: 16px;
    line-height: 1.5;
    box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05);
    border-collapse: collapse;
    border: 1px solid #94a3b8;
}

/* Название таблицы*/
.featureInfo.table caption h3 {
    text-align: left;
    margin-bottom: 20px;
}

/* Общее для ячеек */
.featureInfo.table tr th,
.featureInfo.table tr td {
    padding: 8px 16px;
    text-align: left;
    white-space: nowrap;
}

/* Горизонтальные границы между строками (кроме посл.) */
.featureInfo.table tr:not(tr:last-of-type) {
    border-bottom: 1px solid #e2e8f0;
}

/* Ячейки с ключами (заголовки) */
.featureInfo.table tr th {
    background-color: #e2e8f0;
    border-right: 1px solid #94a3b8;
    color: #334155;
}

/* Горизонтальные границы между строками (кроме посл.) для ключей (светлее) */
.featureInfo.table tr:not(tr:last-of-type) th {
    border-bottom: 1px solid #f8fafc;
}

/* Выделение четных столбцов */
.featureInfo.table tr td:nth-child(odd) {
    background-color: #f8fafc;
}
```

#### Пояснения

1. Шаблон - HTML-разметка с указанием полей, в которые вставляются данные. Шаблонизатор Freemarker поддерживает разные типы данных, циклы, условия и различные функции.

2. Geoserver отдает данные в формате:

```json
{
  "type": {
    "name": "Имя таблицы",
    "attributes": [
      {
        "isGeometry": true,
        "name": "имя_1"
      },
      {
        "isGeometry": false,
        "name": "имя_1"
      },
      {
        "isGeometry": false,
        "name": "имя_2"
      }
    ]
  },
  "features": [
    {
      "attributes": [
        {
          "value": "Значение_1_1"
        },
        {
          "value": "Значение_1_2"
        },
        {
          "value": "Значение_1_3"
        }
      ]
    },
    {
      "attributes": [
        {
          "value": "Значение_2_1"
        },
        {
          "value": "Значение_2_2"
        },
        {
          "value": "Значение_2_3"
        }
      ]
    }
  ]
}

```

`<caption><h3>${type.name}</h3></caption>` - Заголовок таблицы

`<#list 0..type.attributes?size-1 as i>` - Проход циклом по параметру `type.attributes`. Переменная i - сам элемент массива `type.attributes`. Цикл от 0 до числа элементов `type.attributes` - 1 (в массиве индексы начинаются с 0). Цикл отрисовывает строки таблицы (так как параметры и значения в таблице должны быть расположены по строкам, а не по столбцам)

` <#if !type.attributes[i].isGeometry && type.attributes[i].name != "db2gse_st_area_shape_" && type.attributes[i].name != "db2gse_sdelength_shape_">` - если элемент массива `type.attributes` имеет параметр `isGeometry: false` и имя не равное `db2gse_sdelength_shape_` и `db2gse_st_area_shape_`, то отрисуется разметка ниже в шаблоне. Код нужен, чтобы в таблицу не попали значения геометрии и значения с названиями `db2gse_sdelength_shape_` и `db2gse_st_area_shape_` .

`<th>${type.attributes[i?index].name?replace("_", " ", "i")?cap_first}</th>` - отрисовка заглавной (первой) ячейки строки (наименование параметра). Где `type.attributes[i?index]` - ссылка на атрибут в массиве по индексу элемента в массиве (по номеру строки),  `name?replace("_", " ", "i")` - в параметре `name` (наименование параметра) ищет все символы `_` и заменяет на пробел (например, "Наименование_параметра" станет "Наименование параметра"), `cap_first` - в параметре `name` (наименование параметра) делает первую букву заглавной

`<#list features as feature>` - проход циклом по значениям параметра

`<td>${feature.attributes[i?index].value}</td>` - отрисовка ячеек таблицы в строке следом за заглавной ячейкой. Где `type.attributes[i?index].value` - ссылка на значение атрибута в массиве по индексу элемента в массиве (по номеру строки)

#### Данные для проверки в песочнице:

Template - код шаблона

Data model

```
type = {"name": "Имя таблицы", "attributes": [{"isGeometry": true, "name": "db2gse_sdelength_shape_"}, {"isGeometry": false, "name": "db2gse_st_area_shape_"}, {"isGeometry": false, "name": "имя_2"}]}

features = [{"attributes": [{"value": "Значение_1_1"}, {"value": "Значение_1_2"}, {"value": "Значение_1_3"}]}, {"attributes": [{"value": "Значение_2_1"}, {"value": "Значение_2_2"}, {"value": "Значение_2_3"}]}]
```

Output Format выбрать HTML
