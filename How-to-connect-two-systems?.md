# How to connect two systems? #

In this example I'll show you how to connect Zendesk with LeanKit using **c-534.io** platform.

Thanks to this integration you'll be able to get all of your tickets from Zendesk and create 1 card in LeanKit for every ticket.

In order to create this integration on your **c-534.io** account you'll need to create one microservice.

What you'll need to proceed:
* **c-534.io** account
* **Zendesk** account with at least one ticket created
* **LeanKit** account

Let's start!

### 1. How to create a microservice.

1. Login to your **c-534.io** account.
2. On the left sidebar click "Microservices".
![](https://github.com/C-534/documentation/raw/master/images/01_new_microservice.png)
3. Fill in the "Microservice name" with e.g. "Get all Zendesk tickets and create cards in LeanKit".
4. As an Input Connector choose "Zendesk, v1.0". 
5. Paste those input connector settings (fill in with your Zendesk account details):
```json
{
  "api_url":"https://INSERT_YOUR_DOMAIN_HERE.zendesk.com/api/v2",
  "api_method":"/tickets.json",
  "http_method":"POST",
  "headers":{},
  "user":{
    "email":"INSERT_YOUR_EMAIL_HERE",
    "api_token":"INSERT_YOUR_API_TOKEN_HERE"
  },
  "rest_data":{
    "ticket":{
      "tags":[
        "tag_printer",
        "tag_fire"
      ],
      "subject":"My printer is on fire!",
      "comment":{
        "body":"The smoke is very colorful."
      },
      "requester":{
        "email":"thecustomer@domain.com",
        "name":"The Customer"
      },
      "priority":"high"
    }
  },
  "error_codes":[
    404,
    500
  ]
}
```
6. As an Onput Connector choose "Leankit Kanban, v1.0". 
7. Paste those input connector settings (fill in with your LeanKit account details):
```json
{
    "command":"AddCards",
    "url":"INSERT_YOUR_HOSTNAME_HERE",
    "optional":{
        "board_id":"INSERT_BOARD_ID_HERE",
        "lane_id":"INSERT_LANE_ID_HERE",
        "position":"INSERT_POSITION_CARD_IN_BOARD_HERE"
    },
    "user":{
        "login":"INSERT_YOUR_EMAIL_HERE,
    }
}
```

7. Uzupełniany konfiguracje w formacie json. 
8. Klikamy w przycisk "Save & Exit".
9. Na liście odnajdujemy nasz mikroserwis i klikamy w jego nazwę.
10. Przechodzimy na zakładkę "Tranformations", gdzie piszemy kod transformacji w języku python. 
11. Klikamy przycisk "Save" i pózniej "Run". 
            * Istnieje możliwość uruchomienia mikro serwisu klikając ikonę play na liście przy stworzonym mikro serwisie.
        
### 2. Wynik uruchomienia.
Wynik uruchomienia procesu można zobaczyć klikając w zakładkę "Monitoring", a następnie w zakładkę "Logs". Z listy dostępnych mikro serwisów wybieramy stworzony wcześniej mikro serwis i klikamy przycisk "Search". Wynik uruchomienia procesu jest także dostępny w kolumnie "Result" lub w zakładce "Logs" po kliknięciu w nazwę naszego mikro serwisu na liście wszystkich mikro serwisów.


### 3. Przykład zestawionego mikro serwisu.

<https://github.com/C-534/examples/blob/master/zendesk/leankit/create_ticket_with_create_card.json>