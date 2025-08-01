1. Script: /usr/local/bin/docker-cleanup.sh

```bash
#!/bin/bash
docker system prune -af --volumes
```

Make it executable:

```bash
chmod +x /usr/local/bin/docker-cleanup.sh
```

2. Service: /etc/systemd/system/docker-cleanup.service

```ini
[Unit]
Description=Docker Cleanup Service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/docker-cleanup.sh
```

3. Timer: /etc/systemd/system/docker-cleanup.timer

```ini
[Unit]
Description=Run Docker Cleanup Weekly

[Timer]
OnCalendar=weekly
Persistent=true

[Install]
WantedBy=timers.target
```

Then run:

```bash
sudo systemctl daemon-reexec
sudo systemctl enable --now docker-cleanup.timer
```
