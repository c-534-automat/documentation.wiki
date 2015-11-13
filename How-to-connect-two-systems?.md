# How to connect two systems? #

In this example I'll show you how to create an integration between Zendesk and LeanKit using **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform.

Thanks to this integration you'll be able to create one **Zendesk** ticket and one **LeanKit** card in one step.

In order to create this integration on your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account you'll need to create one **Microservice**.

What you'll need to proceed:
* **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account
* **<a href="http://www.zendesk.com" target="_blank">Zendesk</a>** account
* **<a href="http://leankit.com" target="_blank">LeanKit</a>** account

**Let's start!** 

### How to create a new Microservice in c-534.io.
<ol>
<li>Login to your <b><a href="http://app.c-534.io" target="_blank">c-534.io</a></b> account.</li>
<li>On the left sidebar click "<b>Microservices</b>".
<div style="text-align:center"><img src ="https://github.com/C-534/documentation/blob/master/images/01_navbar_microservice.png" /></div></li>
<li>Click "<b>New microservice</b>" button.</li>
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
<ol start=7>
<li>As an <b>Output Connector</b> choose "<b>Leankit Kanban, v1.0</b>".</li>
<li>Paste these <b>Output Connector</b> settings (fill in with your LeanKit account details):</li>
</ol>
```json
{
    "command": "AddCard",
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
<ol start=9>
<li>Click "<b>Save</b>".</li>
<li>Click "<b>Transformation</b>" tab.</li>
<div style="text-align:center"><img src ="https://github.com/C-534/documentation/blob/master/images/03_transformation_tab_marked.png" /></div>
<li>Paste this Python code (fill in with your LeanKit card type):</li>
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
<ol start=12>
<li>Click "<b>Save</b>".</li>
</ol>
Now you are all set! Just hit "**Run**" to run once your newly created Microservice.
![](https://github.com/C-534/documentation/blob/master/images/05_run_microservice_marked.png)


Please wait approx. 2-3 seconds and check **Microservice Logs** by hitting the **Logs** tab.

If last status log is "**Microservice finished.**" it means that you should have a new ticket created in **Zendesk** and a new card in **LeanKit**.

**New LeanKit card**:
<p style="text-align:center"><img src ="https://github.com/C-534/documentation/blob/master/images/04_new_leankit_card.png" /></p>

**New Zendesk ticket**:
<p style="text-align:center"><img src ="https://github.com/C-534/documentation/blob/master/images/06_new_zendesk_ticket.png" /></p>


That's it! Thank you for taking your time to finish this tutorial and good luck creating new integrations with **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**! With c-534.io you can connect any system with REST API!