---
title: User Profile - Advanced
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
🚧 There are also advanced options for your user profile.  

The advanced sample is under development:

```yaml
cli:
  allowed_loggers:
    - ascend
  log_level: DEBUG
  log_handler: rich
  log_format: custom
  log_custom_format: "[%(name)33s] %(message)s"
  log_custom_datefmt: "%X"
  log_file_path: ~/.ascend/logs/ascend.log.json
  log_file_max_bytes: 10485760
  log_file_backup_count: 10
tracing:
  otlp_endpoint: localhost:4317
  attributes:
    deployment: local
    user: your_name # suggest using your github username to be consistent with gh actions labels
```
