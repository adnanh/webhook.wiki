# Hook examples

# Incoming Github webhook
```json
[
  {
    "id": "redeploy-webhook",
    "execute-command": "/var/scripts/redeploy-webhook.sh",
    "command-working-directory": "/var/webhook",
    "pass-arguments-to-command":
    [
      {
        "source": "payload",
        "name": "head"
      }
    ],
    "trigger-rule":
    {
      "and":
      [
        {
          "match":
          {
            "type": "payload-hash-sha1",
            "secret": "your-secret",
            "parameter":
            {
              "source": "header",
              "name": "X-Hub-Signature"
            }
          }
        },
        {
          "match":
          {
            "type": "value",
            "value": "refs/heads/master",
            "parameter":
            {
              "source": "payload",
              "name": "ref"
            }
          }
        }
      ]
    }
  }
]

```
