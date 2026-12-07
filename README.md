# postfix-smtp-proxy
Postfix поддерживает работу с SMTP-прокси


# example send 
swaks --to user@external.lan --server  127.0.0.1 --port 8025 --body "<h1>Hi</h1>HTML.</p>" --from info@internal.lan --tls --header "Subject: Test alert subject text" --h-Content-Type 'text/html; charset=utf-8'