# PostgreSQL Custom Logging Prefix

1. Shell inside postgresql pod and vi the postgresql config file (depends on config path or use psql first then use 
  ```sql
  SHOW config_file;
  ```
  )
  to show the config path.

2. find log_line_prefix, log_statement and change the parameter as you want refer from this document https://www.postgresql.org/docs/current/runtime-config-logging.html .

## (optional) 

3. In case of logs have to be keep, find logging_collector and uncomment it then change value from off to on.
