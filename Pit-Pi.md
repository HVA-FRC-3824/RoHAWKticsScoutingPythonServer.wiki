The Raspberry Pi in the pit is for calculations and syncing with the drive team (usb/bluetooth).

## Starting
Start the tmux session and then the server. Make sure that the event_id in pit_config.json is correct.
```
tmux new -s 3824_pit
sh pit.sh
tmux detach
```

## Accessing the session
```
tmux attach 3824_pit
... do work ...
tmux detach
```
