## 1. Welcome.
**c-534.io is an Integration Platform as a Service to easily connect systems using REST API.**

## 2. Basic Concepts.
1. **Microservice** - main part of the c-534.io platform with ability to use almost any REST API available.



2. **Transformacja** jest to konwersja formatu danych otrzymanych przez konektor wejściowy do formatu danych, które mają być przesłane przez konektor wyjściowy.

3. **Konektor wejściowy** jest to część mikro serwisu, odpowiedzialna za pobieranie, wysyłanie danych. Obsługuje tylko jeden format danych.

4. **Konektor wyjściowy** jest to część mikro serwisu, odpowiedzialna za wysyłanie danych. Obsługuje tylko jeden format danych.
    
5.  **Konektor aktywny** (webhook) jest to konektor, który jest uruchamiany ręcznie  przez użytkownika.

6. **Konektor pasywny** (trigger) jest to konektor, który może być uruchomiony automatycznie przez inny mikro serwis, zgodnie z harmonogramem.