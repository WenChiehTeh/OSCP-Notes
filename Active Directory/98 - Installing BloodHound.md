---
tags: [oscp, active-directory, bloodhound, setup]
aliases: [Installing BloodHound, BloodHound CE Setup, BloodHound Docker]
---

# :LiPackage: Installing BloodHound (CE)

Back to [[00 - AD Playbook (Assumed Breach)]]

One-time setup of BloodHound Community Edition via Docker. Usage is in [[06 - BloodHound]].

## :LiDownload: First-Time Installation

```bash
:: 1. Install the Docker engine + compose plugin
sudo apt install -y docker.io docker-compose-v2

:: 2. Start the daemon and enable it on boot
sudo systemctl enable --now docker

:: 3. Confirm it is running
sudo systemctl status docker --no-pager

:: 4. Grab the official CE compose file
curl -L https://ghst.ly/getbhce -o docker-compose.yml
```

## :LiPlay: First Launch

```bash
:: From the folder with docker-compose.yml
sudo docker compose up -d

:: Verify three containers are up (bloodhound + two DBs)
sudo docker ps

:: Grab the one-time admin password from the logs
sudo docker compose logs bloodhound | grep -i "password"
```

Then browse to `http://localhost:8080` and log in as `admin` with that password (it forces a reset). On later runs you log in with the password you set.

## :LiRefreshCw: Subsequent Runs

```bash
:: Start the daemon if needed, then bring CE up
sudo systemctl start docker

sudo docker compose up -d
```

## :LiTrash2: Stopping

```bash
:: Stop (keeps your imported data + login)
sudo docker compose down

:: Nuke everything incl. data + admin password (only if locked out)
sudo docker compose down -v
```

## :LiTriangleAlert: Common Errors & Fixes

> [!bug] `Unit docker.service not found`
> The Docker engine is not installed, only the compose plugin: `sudo apt install docker.io`.

> [!bug] `Cannot connect to the Docker daemon`
> `sudo systemctl start docker`.

> [!bug] `permission denied ... /var/run/docker.sock`
> Use `sudo`, or add yourself to the group once: `sudo usermod -aG docker $USER` then log out and back in.

## :LiRepeat: Next

- Collect and read the graph: [[06 - BloodHound]]
