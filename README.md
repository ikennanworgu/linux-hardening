# Linux Hardening Project

A bash script that applies security hardening measures to Ubuntu Server based on CIS security benchmarks.

## Objective

Harden a Linux server by disabling insecure defaults, enforcing password policies, and enabling firewall protection.

## Environment

- OS: Ubuntu Server 26.04 LTS
- Platform: VirtualBox VM
- Script: Bash

## What the Script Does

| Control | Description | Status |
|---|---|---|
| SSH Hardening | Disable root SSH login | Applied |
| Password Policy | Set 90 day password expiry | Applied |
| Firewall | Enable UFW firewall | Applied |

## How to Run

sudo bash hardening.sh

## Results

- Root SSH login disabled
- Password expiry set to 90 days
- Firewall active and enabled on startup

## Skills Demonstrated

- Linux server administration
- Security hardening and CIS benchmarks
- Bash scripting
- Firewall configuration

