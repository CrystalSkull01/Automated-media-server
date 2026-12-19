
# Building a Two-Server Media Management System

This section explains how to expand the home server setup by using two Ubuntu servers. One server handles media applications and management, while the second server provides dedicated storage.

### Physical Server Setup

Photo of the physical equipment used in the home media-server setup, including the server laptop and SLT Fibre router.

![Physical server setup](docs/images/two-server-physical-setup.webp)

# Introduction

This tutorial is a continuation and extension of my **[Home Labbing 101](https://github.com/CrystalSkull01)** project.

Building upon the foundational concepts and infrastructure introduced in Home Labbing 101, this project takes the home lab to the next level by developing a **Two-Server Automated Media Management System**.

The goal is to create a self-hosted entertainment environment that brings together media streaming, automated media management, and content requests in one integrated setup.

Throughout this tutorial, I will walk through the configuration and integration of services such as:

- **Jellyfin** – Self-hosted media streaming server.
- **Seerr** – Media discovery and request management.
- **Automated Media Management** – Streamlining media acquisition and library organization.
- **Custom CSS** – Personalizing the Jellyfin interface with a Netflix-inspired design.
- **Two-Server Architecture** – Organizing and managing services across two Ubuntu-based servers.

This project documents the practical implementation, configurations, challenges, and solutions encountered while expanding my home lab into a more complete self-hosted media infrastructure.

> **Note:** If you haven't completed Home Labbing 101 yet, I recommend starting there before following this tutorial.


## 1. Understanding the Two-Server Architecture

Instead of storing everything on one machine, we separate application processing and storage.

### Server 1 – Main Application Server (BOSA 1)

- Ubuntu Server 24.04 LTS
- Docker and Docker Compose
- Jellyfin
- qBittorrent
- Radarr
- Sonarr
- Prowlarr
- Seerr
- Cloudflare Tunnel

### Server 2 – Storage Server (BOSA 2)

- Ubuntu Server 24.04 LTS
- Dedicated media storage
- Dedicated download storage
- NFS file sharing

### Network Architecture

```text
                    Internet
                       |
                Cloudflare Tunnel
                       |
                 BOSA 1 Server
                  192.168.1.15
                       |
        ---------------------------------
        |              |                |
      Seerr          Jellyfin        Media Stack
                                       |
                         ----------------------------
                         |            |             |
                      Radarr        Sonarr       Prowlarr
                         |            |
                         -------------
                               |
                          qBittorrent
                               |
                         NFS Connection
                               |
                        BOSA 2 Server
                         192.168.1.11
                               |
                   ------------------------
                   |                      |
                Downloads              Media
                 Folder               Library
```

The main server runs the applications, while BOSA 2 stores the media and downloaded files.

---

## Screenshots

### Seerr – Media Request Management

**Discover Dashboard**

![Seerr Discover Dashboard](docs/images/seerr-discover-dashboard.webp)

**Requests Page**

![Seerr Requests Page](docs/images/seerr-requests-page.webp)


## 2. Preparing the Storage Server (BOSA 2)

First, create the directories required to organise the media library and downloads.

### Create the Directory Structure

**On BOSA 2:**

```bash
sudo mkdir -p /server_HP/Jellyfin/Anime
sudo mkdir -p /server_HP/Jellyfin/Movies
sudo mkdir -p "/server_HP/Jellyfin/TV Shows"
sudo mkdir -p "/server_HP/Jellyfin/Sinhala Movies"

sudo mkdir -p /server_HP/Downloads/complete
sudo mkdir -p /server_HP/Downloads/incomplete
```

The resulting directory structure:

```text
/server_HP/
│
├── Jellyfin/
│   ├── Anime/
│   ├── Movies/
│   ├── TV Shows/
│   └── Sinhala Movies/
│
└── Downloads/
    ├── complete/
    └── incomplete/
```

### Configure Permissions

The media applications use UID and GID 1000.

```bash
sudo chown -R 1000:1000 /server_HP/Jellyfin
sudo chown -R 1000:1000 /server_HP/Downloads
```

---

## 3. Setting Up NFS File Sharing

NFS (Network File System) allows one Linux server to access directories stored on another Linux server over the network.

We use NFS to connect BOSA 1 to the storage directories on BOSA 2.

### Install NFS Server

**On BOSA 2:**

```bash
sudo apt update
sudo apt install nfs-kernel-server -y
```

### Configure NFS Exports

Open the exports configuration:

```bash
sudo nano /etc/exports
```

Add the following:

```text
/server_HP/Jellyfin 192.168.1.15(rw,sync,no_subtree_check)
/server_HP/Downloads 192.168.1.15(rw,sync,no_subtree_check)
```

Save the file and apply the configuration:

```bash
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
```

Check the exported directories:

```bash
sudo exportfs -v
```

### Install the NFS Client

**On BOSA 1:**

```bash
sudo apt update
sudo apt install nfs-common -y
```

### Create Mount Directories

```bash
sudo mkdir -p /mnt/bosa2-media
sudo mkdir -p /mnt/bosa2-downloads
```

### Mount the Shared Directories

```bash
sudo mount 192.168.1.11:/server_HP/Jellyfin /mnt/bosa2-media

sudo mount 192.168.1.11:/server_HP/Downloads /mnt/bosa2-downloads
```

### Verify the Mounts

```bash
df -h
```

Check the media directory:

```bash
ls /mnt/bosa2-media
```

Check the downloads directory:

```bash
ls /mnt/bosa2-downloads
```

You should see the folders created on BOSA 2.

### Configure Automatic Mounting

To make the mounts persistent after restarting BOSA 1, edit:

```bash
sudo nano /etc/fstab
```

Add:

```text
192.168.1.11:/server_HP/Jellyfin /mnt/bosa2-media nfs defaults,_netdev,nofail,x-systemd.automount 0 0

192.168.1.11:/server_HP/Downloads /mnt/bosa2-downloads nfs defaults,_netdev,nofail,x-systemd.automount 0 0
```

Save the file.

**Important:** NFS should be accessible only to trusted machines on your private network. Do not expose NFS directly to the internet.

---

## 4. Installing Docker Media Management Applications

We use Docker Compose to run multiple applications together.

The applications are:

| Application | Purpose |
|---|---|
| qBittorrent | Download client |
| Radarr | Movie management |
| Sonarr | TV series and anime management |
| Prowlarr | Indexer management |
| Seerr | Media request management |

### Create Application Directories

**On BOSA 1:**

```bash
sudo mkdir -p /DATA/AppData/qbittorrent
sudo mkdir -p /DATA/AppData/radarr
sudo mkdir -p /DATA/AppData/sonarr
sudo mkdir -p /DATA/AppData/prowlarr
sudo mkdir -p /DATA/AppData/seerr

sudo chown -R 1000:1000 /DATA/AppData
```

Create the Docker Compose directory:

```bash
sudo mkdir -p /opt/media-stack
cd /opt/media-stack
```

### Create the Docker Compose File

```bash
sudo nano docker-compose.yml
```

Add the configuration:

```yaml
name: media-stack

services:

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Colombo
      - WEBUI_PORT=8085
    volumes:
      - /DATA/AppData/qbittorrent:/config
      - /mnt/bosa2-downloads:/downloads
    ports:
      - 8085:8085
      - 6881:6881
      - 6881:6881/udp
    restart: unless-stopped

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Colombo
    volumes:
      - /DATA/AppData/radarr:/config
      - /mnt/bosa2-downloads:/downloads
      - /mnt/bosa2-media:/media
    ports:
      - 7878:7878
    restart: unless-stopped

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Colombo
    volumes:
      - /DATA/AppData/sonarr:/config
      - /mnt/bosa2-downloads:/downloads
      - /mnt/bosa2-media:/media
    ports:
      - 8989:8989
    restart: unless-stopped

  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Colombo
    volumes:
      - /DATA/AppData/prowlarr:/config
    ports:
      - 9696:9696
    restart: unless-stopped

  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    container_name: seerr
    environment:
      - TZ=Asia/Colombo
    volumes:
      - /DATA/AppData/seerr:/app/config
    ports:
      - 5055:5055
    restart: unless-stopped
```

Save the file.

### Start the Applications

```bash
sudo docker compose up -d
```

Check the running containers:

```bash
sudo docker ps
```

### Access the Applications

| Application | Local URL |
|---|---|
| qBittorrent | http://192.168.1.15:8085 |
| Radarr | http://192.168.1.15:7878 |
| Sonarr | http://192.168.1.15:8989 |
| Prowlarr | http://192.168.1.15:9696 |
| Seerr | http://192.168.1.15:5055 |
| Jellyfin | http://192.168.1.15:8097 |

---

## 5. Configuring qBittorrent

qBittorrent acts as the download client used by Radarr and Sonarr.

### First Login

Open:

```text
http://192.168.1.15:8085
```

The default administrator username is:

```text
admin
```

For the LinuxServer Docker image, the first-time temporary password can be retrieved using:

```bash
sudo docker logs qbittorrent 2>&1 | grep -i password
```

Use the temporary password to log in.

### Set Permanent Credentials

1. Open **Tools → Options → Web UI**.
2. Locate the authentication settings.
3. Set a permanent username and strong password.
4. Save the configuration.

Keep the credentials private.

### Configure Download Directories

In qBittorrent, open **Tools → Options → Downloads**.

Set:

| Setting | Directory |
|---|---|
| Default Save Path | `/downloads/complete` |
| Keep incomplete torrents in | `/downloads/incomplete` |

This keeps incomplete and completed downloads separate.

---

## 6. Configuring Radarr for Movies

Radarr manages the movie library and communicates with qBittorrent.

Open:

```text
http://192.168.1.15:7878
```

### Add the Movie Root Folder

Go to:

**Settings → Media Management → Root Folders**

Add:

```text
/media/Movies
```

### Configure the Download Client

Go to:

**Settings → Download Clients → Add → qBittorrent**

Enter:

| Field | Value |
|---|---|
| Name | qBittorrent |
| Host | qbittorrent |
| Port | 8085 |
| Username | Your qBittorrent username |
| Password | Your qBittorrent password |
| Category | radarr |
| Use SSL | Disabled |

Click **Test**, then **Save** if successful.

---

## 7. Configuring Sonarr for TV Shows and Anime

Sonarr manages television series and anime.

Open:

```text
http://192.168.1.15:8989
```

### Configure TV Shows

Go to:

**Settings → Media Management → Root Folders**

Add:

```text
/media/TV Shows
```

### Configure Anime

Add another root folder:

```text
/media/Anime
```

When adding a series, select the appropriate series type:

- Standard for regular television shows.
- Anime for anime series.

For example:

```text
/media/TV Shows/Modern Family
```

```text
/media/Anime/Example Anime
```

Do not store regular television shows in the Anime directory.

### Configure the Download Client

Go to:

**Settings → Download Clients → Add → qBittorrent**

Use:

| Field | Value |
|---|---|
| Name | qBittorrent |
| Host | qbittorrent |
| Port | 8085 |
| Username | Your qBittorrent username |
| Password | Your qBittorrent password |
| Category | sonarr |
| Use SSL | Disabled |

Click **Test**, then **Save**.

---

## 8. Connecting Prowlarr to Radarr and Sonarr

Prowlarr manages indexers and synchronises them with the media management applications.

Open:

```text
http://192.168.1.15:9696
```

### Add Indexers

1. Go to **Indexers**.
2. Select **Add Indexer**.
3. Choose supported indexers that provide lawful access to the content you are permitted to download.
4. Test each indexer.
5. Save successfully configured indexers.

### Connect Radarr

1. Go to **Settings → Apps**.
2. Select **Add Application**.
3. Choose Radarr.
4. Enter:

| Field | Value |
|---|---|
| Name | Radarr |
| Prowlarr Server | http://prowlarr:9696 |
| Radarr Server | http://radarr:7878 |
| API Key | Radarr API key |

5. Select **Full Sync**.
6. Test and save.

### Connect Sonarr

Repeat the process using:

| Field | Value |
|---|---|
| Name | Sonarr |
| Prowlarr Server | http://prowlarr:9696 |
| Sonarr Server | http://sonarr:8989 |
| API Key | Sonarr API key |

Select **Full Sync**, test and save.

---

## 9. Understanding the Media Request Workflow

Seerr provides an interface where users can request movies and television shows.

Open:

```text
http://192.168.1.15:5055
```

Connect Seerr to:

- Jellyfin for user authentication and library information.
- Radarr for movie requests.
- Sonarr for TV and anime requests.

Use the corresponding application API keys and internal Docker addresses where supported.

### Request Workflow

```text
User
 |
 v
Seerr
 |
 v
Request approval
 |
 v
Radarr / Sonarr
 |
 v
Prowlarr
 |
 v
Available release search
 |
 v
qBittorrent
 |
 v
BOSA 2 Downloads
 |
 v
Radarr / Sonarr import
 |
 v
BOSA 2 Media Library
 |
 v
Jellyfin
```

### Important Points

- Auto-approval permissions allow eligible users to have their requests approved automatically.
- Approval does not guarantee that a release is available.
- Unreleased movies must wait until a suitable release becomes available.
- Sonarr and Radarr must find a suitable release before sending it to qBittorrent.
- Downloads are subject to the qBittorrent download schedule and rate limits.
- Radarr and Sonarr import completed files into their configured media directories.

---

## 10. Setting Up Download Scheduling

qBittorrent supports alternative speed limits and a scheduler.

However, alternative speed limits only change the transfer speed. They do not guarantee that all torrents are completely paused outside a specified schedule.

For a strict download window, use an automated pause/resume solution that:

- Pauses all torrents at 7:00 AM.
- Resumes eligible torrents at 12:00 AM.
- Accounts for the server timezone.
- Handles newly added torrents outside the permitted window.

Set the server timezone to Sri Lanka time if local-time scheduling is required:

```bash
sudo timedatectl set-timezone Asia/Colombo
```

Verify:

```bash
timedatectl
```

The expected timezone is:

```text
Asia/Colombo
```

Always test the pause/resume automation before relying on it.

---

## 11. Configuring Cloudflare Tunnel for Seerr

Seerr can be made accessible outside the home network through the existing Cloudflare Tunnel.

This allows users to submit media requests without connecting to Tailscale.

### Add a Public Hostname

1. Log in to the Cloudflare Zero Trust Dashboard.
2. Navigate to **Networks → Tunnels**.
3. Select your existing tunnel.
4. Open **Public Hostnames** or the published application configuration.
5. Add a hostname.

Use:

| Field | Value |
|---|---|
| Subdomain | requests |
| Domain | Your domain |
| Service Type | HTTP |
| URL | 192.168.1.15:5055 |

Save the configuration.

Your Seerr service can now be accessed using:

```text
https://requests.yourdomain.com
```

### Security Recommendations

- Use strong passwords for Seerr accounts.
- Keep administrator accounts private.
- Avoid enabling automatic approval for unknown public users.
- Keep qBittorrent, Radarr, Sonarr and Prowlarr private.
- Never publish Docker credentials, API keys or Cloudflare Tunnel tokens.
- Consider Cloudflare Access if you want additional restrictions on who can access your services.

---

## 12. Troubleshooting and Maintenance

### Check Docker Containers

```bash
sudo docker ps
```

### View Application Logs

```bash
sudo docker logs qbittorrent
sudo docker logs radarr
sudo docker logs sonarr
sudo docker logs prowlarr
sudo docker logs seerr
```

### Restart an Individual Application

```bash
sudo docker restart qbittorrent
```

Replace `qbittorrent` with the relevant container name.

### Check NFS Mounts

```bash
df -h
```

### Check Server Timezone

```bash
timedatectl
```

### Verify Media and Download Folders

```bash
ls /mnt/bosa2-media
ls /mnt/bosa2-downloads
```

### Troubleshooting qBittorrent Authentication

If Radarr or Sonarr reports an authentication failure:

1. Verify the qBittorrent username and password.
2. Confirm the host is `qbittorrent` and port is `8085`.
3. Check the qBittorrent logs.
4. Check whether repeated failed login attempts have triggered an IP ban.
5. Avoid repeatedly testing incorrect credentials.
6. Update the credentials in both Radarr and Sonarr after changing them.

A successful connection test in Radarr does not automatically configure Sonarr. Each application requires its own download-client configuration.

---

## Final Architecture

The completed system separates storage, applications and remote access.

| Component | Responsibility |
|---|---|
| BOSA 1 | Main application server |
| BOSA 2 | Dedicated storage server |
| NFS | Network storage connection |
| Docker | Application deployment |
| qBittorrent | Download client |
| Radarr | Movie management |
| Sonarr | TV and anime management |
| Prowlarr | Indexer management |
| Seerr | User media requests |
| Jellyfin | Media streaming |
| Cloudflare Tunnel | External access |

This architecture provides a central media management system while keeping the storage on a separate machine.



## Jellyfin Custom CSS Theme Installation

This section explains how to install and apply the custom Netflix-inspired CSS theme to the Jellyfin media server. The theme transforms the default Jellyfin interface into a modern streaming platform with a dark background, red accents, improved media cards, and customized navigation.

### Step 1 – Locate the Custom CSS File

The custom CSS file is included in this repository under:

```text
config/jellyfin/custom.css
```

Open the file and copy its entire contents.

### Step 2 – Access the Jellyfin Dashboard

1. Open your Jellyfin server in a web browser.
2. Log in using an administrator account.
3. Navigate to the **Dashboard**.
4. Select **General** from the server settings.

### Step 3 – Add the Custom CSS

1. Locate the **Custom CSS code** section.
2. Paste the copied CSS code into the text area.
3. Make sure the complete CSS content has been added.

### Step 4 – Save the Configuration

Click the **Save** button at the bottom of the General settings page.

Jellyfin will save the custom styling configuration.

### Step 5 – Refresh the Browser

After saving the CSS:

- Windows/Linux: `Ctrl + F5`
- macOS: `Cmd + Shift + R`

This forces the browser to reload the interface with the updated styling.

### Step 6 – Verify the Custom Theme

Once the browser refreshes, the custom theme should be visible throughout the Jellyfin interface.

The following screenshots demonstrate the appearance of the Jellyfin interface after applying the CSS theme.

### Jellyfin Home Dashboard

The Jellyfin home screen displays the media categories and the Continue Watching section with the customized styling.

![Jellyfin home dashboard](docs/images/jellyfin-home-dashboard.webp)

### Media Details Page

The media details page displays the title information, playback options, media format, and description with the customized layout.

![Media details page](docs/images/harry-potter-media-details.webp)

### Movies Library

The Movies library displays the available movie collection and its poster artwork using the customized media card styling.

![Movies library](docs/images/movies-library.webp)

### Important Notes

- This CSS theme is designed for Jellyfin 10.10.x and tested against version 10.10.7.
- The theme changes the appearance of Jellyfin without modifying the underlying media files or database.
- Keep a backup of your existing custom CSS before replacing it.
- Inter font is imported from Google Fonts and requires internet access to load.
- Some styling may require adjustments following future Jellyfin updates.



