# Linux Server Hardening

A Bash script for applying basic security settings to a fresh Ubuntu/Debian server in a local virtual machine.

## What it configures

- SSH root and password login settings, plus authentication retry limits
- UFW defaults and SSH/HTTP/HTTPS rules
- Fail2ban SSH protection
- Automatic security updates
- Disabling selected unused services

## Usage

Review the script before running it. Test in a disposable Ubuntu VM first:

```bash
bash -n hardening.sh
sudo ./hardening.sh --dry-run
sudo ./hardening.sh
```

The script requires root privileges and changes system configuration. In particular, disabling SSH password login can lock you out if key-based access is not already working. Confirm your SSH access and firewall rules before running it on any remote machine.

## Files

- `hardening.sh` — hardening script
- `checklist.md` — configuration checklist

This project is intended for systems you own or are authorized to administer. Review and adapt every setting for your environment; it is not a substitute for a full security baseline.
