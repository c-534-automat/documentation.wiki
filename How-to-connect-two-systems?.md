# How to connect two systems? #

In this example I'll show you how to connect Zendesk with LeanKit using **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform.

Thanks to this integration you'll be able to get all of your tickets from Zendesk and create 1 card in LeanKit for every ticket.

In order to create this integration on your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account you'll need to create one microservice.

What you'll need to proceed:
* **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account
* **<a href="http://www.zendesk.com" target="_blank">Zendesk</a>** account with at least one ticket created
* **<a href="http://leankit.com" target="_blank">LeanKit</a>** account

Let's start!1. 

### 1. How to create a Microservice in c-534.io.
<ol>
<li>Login to your <b><a href="http://app.c-534.io" target="_blank">c-534.io</a></b> account.</li>
<li>On the left sidebar click "<b>Microservices</b>".
<div style="text-align:center"><img src ="https://github.com/C-534/documentation/blob/master/images/01_navbar_microservice.png" /></div></li>
<li>Fill in the "<b>Microservice name</b>" with e.g. "Get all Zendesk tickets and create cards in LeanKit".</li>
<li>As an <b>Input Connector</b> choose "<b>Zendesk, v1.0</b>".</li>
<li>Paste these <b>Input Connector</b> settings (fill in with your Zendesk account details):</li>
</ol>
```json
{
  "api_url": "https://INSERT_YOUR_DOMAIN_HERE.zendesk.com/api/v2",
  "api_method": "/tickets.json",
  "http_method": "POST",
  "headers": {},
  "user": {
    "email": "INSERT_YOUR_EMAIL_HERE",
    "api_token": "INSERT_YOUR_API_TOKEN_HERE"
  },
  "rest_data": {
    "ticket": {
      "tags": ["tag_printer", "tag_fire"],
      "subject": "My printer is on fire!",
      "comment": {"body": "The smoke is very colorful."},
      "requester":{
        "email": "thecustomer@domain.com",
        "name": "The Customer"
      },
      "priority": "high"
    }
  },
  "error_codes": [404, 500]
}
```
<ol start=6>
<li>As an <b>Output Connector</b> choose "<b>Leankit Kanban, v1.0</b>".</li>
<li>Paste these <b>Output Connector</b> settings (fill in with your LeanKit account details):</li>
</ol>
```json
{
    "command": "AddCards",
    "url": "INSERT_YOUR_HOSTNAME_HERE",
    "optional": {
        "board_id": "INSERT_BOARD_ID_HERE",
        "lane_id": "INSERT_LANE_ID_HERE",
        "position": "INSERT_POSITION_CARD_IN_BOARD_HERE"
    },
    "user": {
        "login": "INSERT_YOUR_LOGIN_HERE",
        "password": "INSERT_YOUR_PASSWORD_HERE"
    }
}
```
<ol start=8>
<li>Click "<b>Save</b>".</li>
<li>Click "<b>Transformation</b>" tab and paste this Python code (fill in with your LeanKit card type):</li>
</ol>
```Python
ticket = in_dict['ticket']
tags = ','.join(ticket['tags'])
parts = ticket['created_at'][:10].split('-')
start_date = '/'.join([parts[1], parts[2], parts[0]])
out_dict = {
    'TypeId': INSERT_LEANKIT_TYPE_CARD_HERE,
    'Title': ticket['subject'],
    'Description': ticket['description'],
    'StartDate': start_date,
    'DueDate': start_date,
    'Tags': tags,
    'Priority': ticket['priority'],
    'ExternalSystemUrl': ticket['url']
}
```

Now you are all set! You can now run your Microservice. Just hit "Run".

Please wait approx. 2-3 seconds and check Microservice logs by hitting the **Logs** tab.

### 2. Wynik uruchomienia.
Wynik uruchomienia procesu można zobaczyć klikając w zakładkę "Monitoring", a następnie w zakładkę "Logs". Z listy dostępnych mikro serwisów wybieramy stworzony wcześniej mikro serwis i klikamy przycisk "Search". Wynik uruchomienia procesu jest także dostępny w kolumnie "Result" lub w zakładce "Logs" po kliknięciu w nazwę naszego mikro serwisu na liście wszystkich mikro serwisów.


### 3. Przykład zestawionego mikro serwisu.

<https://github.com/C-534/examples/blob/master/zendesk/leankit/create_ticket_with_create_card.json>