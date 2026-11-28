`~/.ssh/config` example

```
Host x86
    HostName syt
    User user
    ProxyCommand nc -X 5 -x 127.0.0.1:1055 %h %p

Host arm
    HostName syt-thor
    User user
    ProxyCommand nc -X 5 -x 127.0.0.1:1055 %h %p
```

