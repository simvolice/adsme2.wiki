### Название API точки: "Добавить новое видео экрано - владельцу"

+ **Метод запроса: "POST"**
+ **Адрес API точки: "/setnewvideotoscheduling"**
+ **Возврат значения в случае успеха: `{
  "code": "ok",
  "resultFromDb": {
    "n": 1,
    "ok": 1
  }
}`**
+ **Возврат всех возможных значений в случае ошибки: `{
  "code": "ok",
  "resultFromDb": {}
}`**
+ **Что нужно передать клиенту: `{"tokenCSRF": "f51bedd4-c8c9-40a2-b0e3-6c69f071ed87", "userId": "dfdf454", "videoId": "dsfdsf444", "dateOfShowVideo": "датаПоказа"} `**
+ **Описание запроса: Здесь где поле "userId", необходимо указать айдишник, компании, который может быть взят из поиска компаний**


### Название API точки: "Получить все видео для экрана - владельца"

+ **Метод запроса: "POST"**
+ **Адрес API точки: "/getallvideoforscreenholder"**
+ **Возврат значения в случае успеха: `{
  "code": "ok",
  "resultFromDb": [
    {
      "_id": "58a9d72567dea51084812f42",
      "originalFileName": "demo",
      "mpdOutputFile": "http://localhost:3000/mpddirectory/BHzntw/output85709.mpd",
      "mp4OutputFile": "http://localhost:3000/mpddirectory/BHzntw/output85709_dashinit.mp4",
      "userId": "58a9d64c67dea51084812f41"
    }
  ]
}`**
+ **Возврат всех возможных значений в случае ошибки: `{
  "code": "ok",
  "resultFromDb": {}
}`**
+ **Что нужно передать клиенту: `{"tokenCSRF": "f51bedd4-c8c9-40a2-b0e3-6c69f071ed87", "sessionToken": "dfdf454"} `**
+ **Описание запроса: Здесь особенностей использования нет**




### Название API точки: "Удалить одно видео для экрана - владельца"

+ **Метод запроса: "POST"**
+ **Адрес API точки: "/deleteoneschedullingvideo"**
+ **Возврат значения в случае успеха: `{
  "code": "ok",
  "resultFromDb": {
    "n": 1,
    "ok": 1
  }
}`**
+ **Возврат всех возможных значений в случае ошибки: `{
  "code": "ok",
  "resultFromDb": {
    "n": 0,
    "ok": 1
  }
}`**
+ **Что нужно передать клиенту: `{"tokenCSRF": "f51bedd4-c8c9-40a2-b0e3-6c69f071ed87", "sessionToken": "dfdf454", "videoSchedullingId": "dsfdsf45455"} `**
+ **Описание запроса: Здесь особенностей использования нет**




### Название API точки: "Дать согласие от экрана - владельца"

+ **Метод запроса: "POST"**
+ **Адрес API точки: "/enableoneschedullingvideo"**
+ **Возврат значения в случае успеха: `{
  "code": "ok",
  "resultFromDb": {
    "n": 1,
    "nModified": 1,
    "ok": 1
  }
}`**
+ **Возврат всех возможных значений в случае ошибки: `{
  "code": "ok",
  "resultFromDb": {
    "n": 0,
    "nModified": 0,
    "ok": 1
  }
}`**
+ **Что нужно передать клиенту: `{"tokenCSRF": "f51bedd4-c8c9-40a2-b0e3-6c69f071ed87", "sessionToken": "dfdf454", "videoSchedullingId": "dsfdsf45455"} `**
+ **Описание запроса: Здесь особенностей использования нет**






### Название API точки: "Получить все видео для календаря"

+ **Метод запроса: "POST"**
+ **Адрес API точки: "/getallvideoforadvertiser"**
+ **Возврат значения в случае успеха: `{
  "code": "ok",
  "resultFromDb": {
    "n": 1,
    "nModified": 1,
    "ok": 1
  }
}`**
+ **Возврат всех возможных значений в случае ошибки: `{
  "code": "ok",
  "resultFromDb": {
    "n": 0,
    "nModified": 0,
    "ok": 1
  }
}`**
+ **Что нужно передать клиенту: `{"tokenCSRF": "f51bedd4-c8c9-40a2-b0e3-6c69f071ed87", "sessionToken": "dfdf454", "userId": "dsfdsf45455"} `**
+ **Описание запроса: Здесь особенностей использования нет**
















