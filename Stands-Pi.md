The Raspberry Pi in the pit is for syncing with the scouts (usb).

## Starting
Start the tmux session and then the server. Make sure that the event_id in stands_config.json is correct.
```
tmux new -s 3824_stands
sh stands.sh
tmux detach
```

## Accessing the session
```
tmux attach 3824_stands
... do work ...
tmux detach
```
