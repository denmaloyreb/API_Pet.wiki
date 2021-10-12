
[Назад](https://github.com/denmaloyreb/API_Pet/wiki) 

# GET Поиск питомца 
Возвращает информацию о питомце по ID.
___


## URL ресурса
`https://petstore.swagger.io/v2/pet/{petId}`

## Параметры

Параметры patch

| Параметр |Тип данных| Описание |
|-----------|----------|-----------|
| petId | integer |Относится к идентификатору (id) питомца информацию о котором вы хотите посмотреть. Рекомендуемые значения: целые положительные числа|

## Пример запроса
### Curl

```
curl -X 'GET' \
  'https://petstore.swagger.io/v2/pet/1504' \
  -H 'accept: application/json'
```
## Пример ответа

Пример ответа на запрос `https://petstore.swagger.io/v2/pet/1504`


```json {

  "id": 1504,
  "category": {
    "id": 1,
    "name": "cats"
  },
  "name": "denni",
  "photoUrls": [
    "string"
  ],
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "status": "available"
}
```
 #### Описание параметров ответа:

| Параметр |Тип данных| Описание |
|-----------|----------|-----------|
| id | integer |Уникальный идентификатор домашнего питомца. Целое положительное число |
| category | object  |Используется для описания категории, к которой принадлежит питомец (например, «Cat», «Dog», «Bird») |
| category/id|  integer |Уникальный идентификатор категории,  к которой принадлежит питомец. Целое положительное число|
| category/name|  string |Название категории,  к которой принадлежит питомец (например, «Cat», «Dog», «Bird») |
| name|  string |Имя питомца|
| photoUrls|  string |Ссылка на изображение питомца|
| tags| array |Особенности питомца (например, "Порода", "Окрас")|
| tags/id| integer |ID особенности|
| tags/name| string |Описание особенности|
| status| string |Статус питомца (например, «Доступен для покупки», «Забронирован», «Продан»). Возможные значения: aviable, pending, sold|


## Пример кода с запросом 
### Go - Native
``` GO
package main

import (
  "fmt"
  "net/http"
  "io/ioutil"
)

func main() {

  url := "https://petstore.swagger.io/v2/pet/1504"
  method := "GET"

  client := &http.Client {
  }
  req, err := http.NewRequest(method, url, nil)

  if err != nil {
    fmt.Println(err)
    return
  }
  res, err := client.Do(req)
  if err != nil {
    fmt.Println(err)
    return
  }
  defer res.Body.Close()

  body, err := ioutil.ReadAll(res.Body)
  if err != nil {
    fmt.Println(err)
    return
  }
  fmt.Println(string(body))
}
```

## Коды сообщений сервера об ошибках

| HTTP код |Код ошибки| Описание |
|-------|--------|-------|
|400| |Указан неверный ID питомца|
|404|1|Питомец не найден|