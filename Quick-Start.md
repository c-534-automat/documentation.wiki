## 1. Welcome.
**c-534.io is an Integration Platform as a Service to easily connect systems using REST API.**

## 2. Basic Concepts.
1. **Microservice** - main part of the c-534.io platform with ability to use almost any REST API available.

![](https://github.com/C-534/documentation/blob/master/images/02_microservice_diagram.png)

2. **Transformacja** jest to konwersja formatu danych otrzymanych przez konektor wejściowy do formatu danych, które mają być przesłane przez konektor wyjściowy.

```Python
servicenow_notification = in_dict.get('data')

out_dict = {
  "Title": servicenow_notification.get('short_description'),
  "Description": servicenow_notification.get('description'),
  "TypeId": 246277520,
  "Priority": 1 
}
```

3. **Konektor wejściowy** jest to część mikro serwisu, odpowiedzialna za pobieranie, wysyłanie danych. Obsługuje tylko jeden format danych.

4. **Konektor wyjściowy** jest to część mikro serwisu, odpowiedzialna za wysyłanie danych. Obsługuje tylko jeden format danych.
    
5.  **Konektor aktywny** (webhook) jest to konektor, który jest uruchamiany ręcznie  przez użytkownika.

6. **Konektor pasywny** (trigger) jest to konektor, który może być uruchomiony automatycznie przez inny mikro serwis, zgodnie z harmonogramem.