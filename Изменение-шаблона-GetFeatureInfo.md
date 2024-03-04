* [Официальная документация](https://docs.geoserver.org/stable/en/user/tutorials/GetFeatureInfo/html.html)
* [Официальная документация по языку шаблонизатора Freemarker](https://freemarker.apache.org/docs/index.html)
* [Песочница для тестирования работы шаблона](https://try.freemarker.apache.org/)

1. Открываем с помощью текстового редактора или создаем файл `content.ftl`

2. Меняем / создаем содержимое:

```html
<div class="container">
    <table class="featureInfo table">
        <caption><h3>${type.name}</h3></caption>
        <tbody>
          <#list 0..type.attributes?size-1 as i>
           <#if !type.attributes[i].isGeometry>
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
"type":"FeatureCollection",
"features":[
   {
      "type":"Feature",
      "id":"dt_gaul_geom.fid-138e3070879",
      "geometry":{
         "type":"MultiPolygon",
         "coordinates":[
            [
               [
                  [
                     XXXXXXXXXX,
                     XXXXXXXXXX
                  ],
                  ...
                  [
                     XXXXXXXXXX,
                     XXXXXXXXXX
                  ]
               ]
            ]
         ]
      },
      "geometry_name":"at_geom",
      "properties":{
         "bk_gaul":X,
         "at_admlevel":0,
         "at_iso3":"XXX",
         "ia_name":"XXXX",
         "at_gaul_l0":X,
         "bbox":[
            XXXX,
            XXXX,
            XXXX,
            XXXX
         ]
      }
   }
],
"crs":{
   "type":"EPSG",
   "properties":{
      "code":"4326"
   }
},
"bbox":[
   XXXX,
   XXXX,
   XXXX,
   XXXX
]
}
```


