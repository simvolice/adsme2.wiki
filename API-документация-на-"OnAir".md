### Название API точки: "Получить все видео для показа из в режиме onAir"

+ **Метод запроса: "POST"**
+ **Адрес API точки: "/getonair"**
+ **Возврат значения в случае успеха: `{
  "code": "ok",
  "resultFromDb": [
    {
      "_id": "58a9d72567dea51084812f42",
      "mpdOutputFile": "http://localhost:3000/mpddirectory/BHzntw/output85709.mpd",
      "mp4OutputFile": "http://localhost:3000/mpddirectory/BHzntw/output85709_dashinit.mp4"
    }
  ]
}`**
+ **Возврат всех возможных значений в случае ошибки: `{
  "code": "ok",
  "resultFromDb": []}`**
+ **Что нужно передать клиенту: `{"tokenCSRF": "f51bedd4-c8c9-40a2-b0e3-6c69f071ed87", "sessionToken": "dfdf454", "dateNow": "дата на текущей показ"}`**
+ **Описание запроса: Здесь особенностей использования нет**





