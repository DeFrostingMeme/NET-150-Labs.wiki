/var/log/btmp only fails login attempts (uses binary), its used for all log in failures.
Journalctl -u sshd records all ssh activity like success, failed, log ins and service events.
It formats this directly into text and focuses only on ssh, its good for troubleshooting ssh issues.