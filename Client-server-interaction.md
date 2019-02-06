## RESTv1

### Режим тренировки
> Режим тренировки не требует обязательной авторизации - представляет собой набор открытых вопросов. К любому вопросу всегда можно перейти или, наоборот, пропустить. В куках запоминается номер последнего решенного вопроса, при последующем переходе на данную страницу загружается следующий вопрос.   
Если пользователь авторизирован, то вопрос соответственно берется с профиля.

__`GET /api/v1/tests/open/questions`__       
```
Response   
{    
    questions: [{
      id,
      question,
      db: {
          title,
          table: [{
            title,
            props:[{
                key,
                value
              }]
          }]
       }
    }]
}
```

__`GET /api/v1/tests/open/questions/:id`__     
```
Response
{    
  id,
  ... 
}
```

__`POST /api/v1/tests/open/questions/:id/check`__  
```
Request
{    
  sql
}    

Response  
200  or   
400 {
   error: {
      type,
      message 
   }   
}
```

### Режим прохождения теста
> Режим прохождения теста требует обязательной авторизации - представляет собой набор вопросов конкретного теста, к которому пользователь имеет доступ.
Пользователь неавторизирован - 401, не имеет доступа - 403

__`GET /api/v1/tests/:testId/`__     
```
Response
{    
  id,
  title,
  description,
  author, 
  available_time,
  questions: [{
    id,
    question,
    ...,
    status,
    count_attempts
  }]
}
```

__`GET /api/v1/tests/:testId/questions/:id`__     
```
Response
{    
  id,
  question,
  ...,
  status,
  count_attempts
}
```

__`POST /api/v1/tests/:testId/questions/:id/check`__  
```
Request
{    
  sql
}    

Response  
200  or   
400 {
   error: {
      type,
      message 
   }   
}
```
