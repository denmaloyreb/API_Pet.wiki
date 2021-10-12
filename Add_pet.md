[Назад](https://github.com/denmaloyreb/API_Pet/wiki) 
# POST Добавление нового питомца

Добавляет сведения о новом питомце в базу.
____
## URL ресурса

`https://petstore.swagger.io/v2/pet`

## Пример запроса
### Curl

``` curl
curl -X 'POST' \
  'https://petstore.swagger.io/v2/pet' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "id": 1504,
  "category": {
    "id": 1,
    "name": "cats"
  },
  "name": "denni",
  "photoUrls": [
    "https//cats.io/cat.jpg"
  ],
  "tags": [
    {
      "id": 1,
      "name": "white"
    }
  ],
  "status": "available"
}'

```

### Параметры тела запроса

| Параметр |Обязательный/Необязательный|Тип данных| Описание |
|-----------|----------|--------|-----------|
| id |Необязательный| integer |Уникальный идентификатор домашнего питомца |
| category | Необязательный |object |Используется для описания категории, к которой принадлежит питомец (например, «Cat», «Dog», «Bird») |
| category/id| Необязательный |integer |Уникальный идентификатор категории,  к которой принадлежит питомец|
| category/name | Необязательный |  string |Название категории,  к которой принадлежит питомец (например, «Cat», «Dog», «Bird») |
| name| **Обязательный**|  string |Имя питомца|
| photoUrls| Необязательный |string |Ссылка на изображение питомца|
| tags|Необязательный| array  | Массив описывает особенности питомца (например, "Порода", "Окрас")|
| tags/id| Необязательный|integer | ID особенности|
| tags/name| Необязательный|string | Описание особенности|
| status| **Обязательный**| string |Статус питомца (например, «Доступен для покупки», «Забронирован», «Продан»). Возможные значения: aviable, pending, sold|

## Пример ответа

``` json
{
  "id": 1504,
  "category": {
    "id": 1,
    "name": "cats"
  },
  "name": "denni",
  "photoUrls": [
    "https//cats.io/cat.jpg"
  ],
  "tags": [
    {
      "id": 1,
      "name": "white"
    }
  ],
  "status": "available"
}
```
### Описание параметров ответа:

| Параметр |Тип данных| Описание |
|-----------|----------|-----------|
| id | integer |Уникальный идентификатор домашнего питомца. Целое положительное число |
| category |  object |Используется для описания категории, к которой принадлежит питомец (например, «Cat», «Dog», «Bird») |
| category/id|  integer |Уникальный идентификатор категории,  к которой принадлежит питомец. Целое положительное число|
| category/name|  string |Название категории,  к которой принадлежит питомец (например, «Cat», «Dog», «Bird») |
| name|  string |Имя питомца|
| photoUrls|  string |Ссылка на изображение питомца|
| tags| array |Особенности питомца (например, "Порода", "Окрас")|
| tags/id| integer |ID особенности|
| tags/name| string |Описание особенности|
| status| string |Статус питомца (например, «Доступен для покупки», «Забронирован», «Продан»). Возможные значения: aviable, pending, sold|


## Пример кода c запросом
### Go Native

``` Go
package main

import (
  "fmt"
  "strings"
  "net/http"
  "io/ioutil"
)

func main() {

  url := "https://petstore.swagger.io/v2/pet"
  method := "POST"

  payload := strings.NewReader(`{
  "id": 1504,
  "category": {
    "id": 1,
    "name": "cats"
  },
  "name": "denni",
  "photoUrls": [
    "https//cats.io/cat.jpg"
  ],
  "tags": [
    {
      "id": 1,
      "name": "white"
    }
  ],
  "status": "available"
}`)

  client := &http.Client {
  }
  req, err := http.NewRequest(method, url, payload)

  if err != nil {
    fmt.Println(err)
    return
  }
  req.Header.Add("accept", "application/json")
  req.Header.Add("Content-Type", "application/json")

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
|405| |Входное значение не соответствует ожидаемому типу данных, диапазону или шаблону|

