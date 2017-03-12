### Название API точки: "Поиск компаний"

+ **Метод запроса: "POST"**
+ **Адрес API точки: "/searchcompany"**
+ **Возврат значения в случае успеха: `{
  "code": "ok",
  "resultFromDb": [
    {
      "_id": "58a9d64c67dea51084812f41",
      "nameOfCompany": "ТОО \"Dior\"",
      "addressOfmonitor": "ул. Сыганака, 15",
      "costOfSecond": {
        "$numberDecimal": "25"
      },
      "graphOfWork": "с 5 до 8"
    }
  ]
}`**
+ **Возврат всех возможных значений в случае ошибки: `{
  "code": "ok",
  "resultFromDb": []
}`**
+ **Что нужно передать клиенту: `{"tokenCSRF": "f51bedd4-c8c9-40a2-b0e3-6c69f071ed87", "searchQuery": "Название компании"}`**
+ **Описание запроса: Нет особенностей**




### Название API точки: "Вернуть все компании"

+ **Метод запроса: "POST"**
+ **Адрес API точки: "/getallcompany"**
+ **Возврат значения в случае успеха: `{
  "code": "ok",
  "resultFromDb": [
    {
      "_id": "58a9d64c67dea51084812f41",
      "nameOfCompany": "ТОО \"Dior\"",
      "addressOfmonitor": "ул. Сыганака, 15",
      "costOfSecond": {
        "$numberDecimal": "25"
      },
      "graphOfWork": "с 5 до 8"
    }
  ]
}`**
+ **Возврат всех возможных значений в случае ошибки: `{
  "code": "ok",
  "resultFromDb": []
}`**
+ **Что нужно передать клиенту: `{"tokenCSRF": "f51bedd4-c8c9-40a2-b0e3-6c69f071ed87"}`**
+ **Описание запроса: Нет особенностей**


### Название API точки: "Вернуть одну компанию"

+ **Метод запроса: "POST"**
+ **Адрес API точки: "/getonecompany"**
+ **Возврат значения в случае успеха: `{
  "code": "ok",
  "resultFromDb": 
    {
      "_id": "58a9d64c67dea51084812f41",
      "nameOfCompany": "ТОО \"Dior\"",
      "addressOfmonitor": "ул. Сыганака, 15",
      "costOfSecond": {
        "$numberDecimal": "25"
      },
      "graphOfWork": "с 5 до 8"
    }
  
}`**
+ **Возврат всех возможных значений в случае ошибки: `{
  "code": "ok",
  "resultFromDb": []
}`**
+ **Что нужно передать клиенту: `{"tokenCSRF": "f51bedd4-c8c9-40a2-b0e3-6c69f071ed87", "id": "айдишник компании"}`**
+ **Описание запроса: Нет особенностей**
