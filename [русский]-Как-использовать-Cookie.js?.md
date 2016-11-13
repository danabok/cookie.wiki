# Что это такое?

Cookie.js - это framework для работы с cookie

# Как добавить cookie?
    //Для добавления cookie используется
    cookie.add(name, value[, options]);
    //где options - объект, который может принимать следующие значения: path, domain, secure

## Как обновить cookie?
    //Вы можете также использовать эту функцию для обновления уже существующего cookie
    cookie.add(name, newValue[, newOptions]);

# Как удалить cookie?
    //Для удаления куки используется
    cookie.remove(name);

# Как получить значение cookie?
    //Что бы получить значение cookie нужно использовать следующую функцию
    cookie.get(name)
    //Это работает только с cookie, добавленными с помощью cookie.add. Что бы управлять cookie можно также напрямую 
    //использовать cookie.manager;