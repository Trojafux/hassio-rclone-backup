# Rclone Backup (Trojafux)

Community fork of [jcwillox/hassio-rclone-backup](https://github.com/jcwillox/hassio-rclone-backup) for Home Assistant OS on amd64 and aarch64. Version 3.4.1.1 uses rclone 1.76.1 with the [Internxt token rotation fix](https://github.com/rclone/rclone/issues/9584). The scheduler and job format are unchanged.

## Installation and migration

Add this repository in the Home Assistant app store under **Repositories** and select **Rclone Backup (Trojafux)**.

`https://github.com/Trojafux/hassio-rclone-backup`

The fork is a separate app. Back up your settings locally. Stop the previous scheduler before starting the fork. Keep the same writable, persistent config path and review the job settings, especially copy versus sync, the schedule and dry-run mode. Keep credentials and config files out of GitHub. Avoid running two writers against the same remote configuration. Update any monitoring that refers to the previous app ID.

For Internxt, compare only the stored expiry times locally before and after fresh jobs. Confirm remote access beyond the original expiry without manual login, then verify the next backup by name and size. An expired session may require a new login. To roll back, stop the fork before restarting the original app.

## Maintenance

[Suggest updates](https://github.com/Trojafux/hassio-rclone-backup/actions/workflows/release.yaml) checks the latest stable rclone release and upstream main on Mondays at 06:17 UTC. It opens review issues. Changes are never merged automatically. If GitHub disables the schedule after inactivity, re-enable it under Actions.

For a release, update the Dockerfile and increment the four-part version in rclone_backup/config.yaml in the same change. Review the diff before merging. [Build and publish](https://github.com/Trojafux/hassio-rclone-backup/actions/workflows/deploy.yaml) checks the binary version, Internxt backend and a local copy on both platforms. Only main publishes the versioned multi-platform image. Wait for successful publication before updating the app. No live cloud account is used by CI.

## Upstream overview

Backup your Home Assistant configuration or backups to over [70 cloud providers](https://rclone.org/#providers) using [Rclone](https://rclone.org/).

This pairs well with the custom integration [Auto Backup](https://github.com/jcwillox/hass-auto-backup) which provides a highly configurable way to create backups and have them deleted after a given period.

Rclone Backup can sync specific backups, e.g. backups starting with `AutoBackup*` to a cloud provider, and when that backup is deleted from Home Assistant it will be removed from the cloud provider as well.

You can also directly sync your Home Configuration e.g. `/config`, `/share`, `/ssl`, `/media` to a cloud service or to another machine using SFTP. Rclone is smart and will only upload changed files.

The addon also supports monitoring rclone and configuring or exploring remotes through [rclone-webui-react](https://github.com/rclone/rclone-webui-react).

![webui-example](https://github.com/jcwillox/hassio-rclone-backup/raw/main/example.png)

## Example

Rclone is a powerful tool, you could for example use the `crypt` and `googledrive` remotes to automatically encrypt your backups and upload them to google drive.

**`rclone.conf`**

```ini
[google]
type = drive
scope = drive
token = REDACTED
; immediately delete backups instead of sending them to the trash
use_trash = false

[hassbackup]
type = crypt
remote = google:Backup/Home Assistant
filename_encryption = off
directory_name_encryption = false
password = REDACTED
password2 = REDACTED
```

**Addon configuration**

```yaml
jobs:
  - name: Sync Daily Backups
    schedule: 10 4 * * *
    command: sync
    sources:
      - /backup
    destination: 'hassbackup:'
    include:
      - DailyBackup*
    exclude: []
    # we can also disable google drive trash using flags
    flags:
      drive-use-trash: false
  # In case we also want to prune backups that are older than 14 days
  - name: Prune Old Backups
    schedule: 10 5 * * *
    command: delete
    sources:
      - 'hassbackup:'
    flags:
      min-age: 14d
dry_run: false
config_path: /homeassistant/rclone.conf
```

## Providers

This is a list of providers this addon supports synchronizing backups with, for an up-to-date list see [rclone.org/#providers](https://rclone.org/#providers).

1Fichier, Akamai Netstorage, Alibaba Cloud (Aliyun) Object Storage System (OSS), Amazon Drive (See note), Amazon S3, Backblaze B2, Box, Ceph, China Mobile Ecloud Elastic Object Storage (EOS), Arvan Cloud Object Storage (AOS), Citrix ShareFile, Cloudflare R2, DigitalOcean Spaces, Digi Storage, Dreamhost, Dropbox, Enterprise File Fabric, Fastmail Files, FTP, Google Cloud Storage, Google Drive, Google Photos, HDFS, Hetzner Storage Box, HiDrive, HTTP, Internet Archive, Jottacloud, IBM COS S3, IDrive e2, IONOS Cloud, Koofr, Leviia Object Storage, Liara Object Storage, Linkbox, Linode Object Storage, Mail.ru Cloud, Memset Memstore, Mega, Memory, Microsoft Azure Blob Storage, Microsoft Azure Files Storage, Microsoft OneDrive, Minio, Nextcloud, OVH, Blomp Cloud Storage, OpenDrive, OpenStack Swift, Oracle Cloud Storage Swift, Oracle Object Storage, ownCloud, pCloud, Petabox, PikPak, premiumize.me, put.io, Proton Drive, QingStor, Qiniu Cloud Object Storage (Kodo), Quatrix by Maytech, Rackspace Cloud Files, rsync.net, Scaleway, Seafile, Seagate Lyve Cloud, SeaweedFS, SFTP, Sia, SMB / CIFS, StackPath, Storj, Synology, SugarSync, Tencent Cloud Object Storage (COS), Uptobox, Wasabi, WebDAV, Yandex Disk, Zoho WorkDrive, The local filesystem.
