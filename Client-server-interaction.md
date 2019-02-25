## RESTv1

### Режим тренировки
> Режим тренировки не требует обязательной авторизации - представляет собой набор открытых вопросов. К любому вопросу всегда можно перейти или, наоборот, пропустить. В куках запоминается номер последнего решенного вопроса, при последующем переходе на данную страницу загружается следующий вопрос.   
Если пользователь авторизирован, то вопрос соответственно берется с профиля.

__`GET /api/v1/tests/open/`__       
```
Response   
{    
  id,
  title,
  description,
  author, 
  questions: [{
    id,
    question,
    database
  }]
}
```

__`GET /api/v1/tests/open/questions`__       
```
Response   
{    
    questions: [{
      id,
      question,
      database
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

__`GET /api/v1/db/open/`__       
```
Response   
{    
    dbs: [{
          title,
          tables: [{
            title,
            props:[{
                key,
                value,
                isKey
              }]
          }]
       }]
}
```

__`GET /api/v1/db/open/:id`__       
```
Response   
{    
   title,
   tables: [{
     title,
     props:[{
       key,
       value,
       isKey
     }]
   }]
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

### Режим администратора - добавление новых вопросов, а также БД
> Режим администратора требует обязательной авторизации.
Пользователь неавторизирован - 401, не имеет права админа - 403.

__`POST /api/v1/db/`__  
```
Request
{    
  title,
  description,
  public,
  tables: [{
    title,
    props:[{
      key,
      value,
      isKey
     }]
  }],
  relations: [{
    from,
    to, 
    type
  }] 
}    

Response  
200 {
  id,
  title,
  description,
  ...,
} or   
400 {
   error: {
      type,
      message 
   }   
}
```

__`POST /api/v1/questions`__  
```
Request
{    
  question,
  db,
  answer
}    

Response  
200 {
  id,
  question,
  ...
} or   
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

### Режим составления теста
> Режим составления теста требует обязательной авторизации.
Пользователь неавторизирован - 401

__`POST /api/v1/tests/`__  
```
Request
{    
  title,
  count_questions,
  available_time,
  public (true/false),
  access_user_list (if false): [{
    id
  }] 
}    

Response  
200 {
  id,
  title,
  description,
  author, 
  available_time,
  questions: [{
    id,
    question,
    ...
  }],
  test_link
} or   
400 {
   error: {
      type,
      message 
   }   
}
```

__`POST /api/v1/group/`__  
```
Request
{    
  name,
  description,
  user_list: [{
    id
  }] 
}    

Response  
200 {
  id,
  name,
  description,
  user_list: [{
    id
  }] 
} or   
400 {
   error: {
      type,
      message 
   }   
}
```

__`GET /api/v1/group/`__  
```

Response  
200 {
  groups: [{
    id,
    name,
    description,
    user_list: [{
      id
    }]
  }] 
} or   
400 {
   error: {
      type,
      message 
   }   
}
```

__`GET /api/v1/group/:id`__  
```

Response  
200 {
  id,
  name,
  ...
} or   
400 {
   error: {
      type,
      message 
   }   
}
```