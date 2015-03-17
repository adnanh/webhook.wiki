# Webhook parameters
```
Usage of ./webhook:
  -hooks="hooks.json": path to the json file containing defined hooks the webhook should serve
  -hotreload=false: watch hooks file for changes and reload them automatically
  -ip="": ip the webhook should serve hooks on
  -port=9000: port the webhook should serve hooks on
  -urlprefix="hooks": url prefix to use for served hooks (protocol://yourserver:port/PREFIX/:hook-id)
  -verbose=false: show verbose output
  -secure=false: use HTTPS instead of HTTP
  -cert="cert.pem": path to the HTTPS certificate pem file
  -key="key.pem": path to the HTTPS certificate private key pem file
```

Use any of the above specified flags to override their default behavior.