# Shuffle workflow: "Wazuh Alert Response"

Webhook trigger -> Forward Alert (Shuffle Tools) -> three actions in parallel:

| Action | Shuffle app | Configuration |
|---|---|---|
| Telegram Alert | Telegram Bot, *Send message* | bot token + analyst chat ID (store as secrets) |
| Email Alert | Email, *Send email smtp* | smtp.gmail.com:587, Gmail **app password** |
| Create TheHive Alert | HTTP, *POST* | `http://THEHIVE_IP:9000/api/v1/alert`, header `Authorization: Bearer <TheHive API key>`, body = [`thehive-create-alert.json`](thehive-create-alert.json) |

Running the three actions in parallel means a failure in one channel does not stop the others.

## Telegram message
```
WAZUH SECURITY ALERT

Attack: $exec.title
Rule ID: $exec.rule_id
Severity Level: $exec.all_fields.rule.level
Host: $exec.all_fields.agent.name
Time: $exec.timestamp
```

## Email
Subject: `[SOC ALERT] Level $exec.all_fields.rule.level - $exec.title`

The HTML body lists severity, rule ID, description and time, plus an **Open in Threat Hunting** link that opens the Wazuh dashboard filtered on `rule.id:$exec.rule_id` for the last 24 hours.
