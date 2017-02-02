# Пример таблицы

```
    items:
        label: items
        type: datatable
        columns:
            name:
                title: Name
                type: string
                validation:
                    length:
                        min:
                            value: 3
                            message: "The name is too short."
            color:
                title: Color
                type: dropdown
                options:
                    red: Red
                    green: Green
                    blue: Blue
                width: 15%
            login:
                title: Login
                type: string
                validation:
                    regex:
                        pattern: "^[a-z0-9]+$"
                        modifiers: "i"
                        message: "The login name can contain only Latin letters and numbers."  
```

Описание тут
> https://github.com/octobercms/october/tree/master/modules/backend/widgets/table


## Возможное решение по привязки события к ячейке

```
$("td[data-column|='login'] input[type|='text']").click(function() {
  alert( "Handler for .click() called." );
});
```



