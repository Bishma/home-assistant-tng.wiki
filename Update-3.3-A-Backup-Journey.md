# Adding Home-Assistant to My Synology/Dropbox Backup Routine

Once upon a time I could comfortably get away with using GitHub as my main backup solution for [Home Assistant](https://www.home-assistant.io). I would backup my secrets.yaml to my home backup routine on the rare times that it changed and I considered the database to be expendable so I was fairly well covered. As Add-Ons have started becoming commonplace and various components have started moving from yaml to integrations we can't count on this any longer.

This solution utilizes the [mr-bjerre/hassio-remote-backup](https://github.com/mr-bjerre/hassio-remote-backup) addon, my home [Synology Diskstation NAS](https://www.synology.com) and [Hyper Backup](https://www.synology.com/en-us/dsm/feature/hyper_backup) which sends encrypted archives to [Dropbox](https://www.dropbox.com).

## Requirements

### Durability

I generally consider a 3-2-1 strategy as a bare minimum for backups and in this case should be sufficient. No one is going to die or lose pay if restoration takes a bit.

+ 3+ copies
  + Running in HASS
  + Backed up on my NAS
  + Backed up to Dropbox
    + I really wish dropbox ended in AS
    + Encrypted and non-public via Hyperbackup
+ 2+ Media
  + Micro-SD (in my Pi)
  + SATA Hard Drive (in my NAS)
  + Dropbox
+ 1 copy offsite
  + *See also:* Dropbox

### Basic Security

@TODO

### I want the HASS part to be self contained

If we need to restore from backup, that restore should be everything needed to be up and running again - including the backup routine. To this end I am going to use Hass&#46;io snapshots, the Hass&#46;io remote backup plugin, and vanilla Home Assistant automations.

### Database Too

It's not expendable anymore. I want my data. I will be fudging 3-2-1 a bit though in that the database will be running on the same disks as one of it's backup locations. But at least there is redundancy in the RAID.

## Prerequisits

+ The Home Assistant device and the Synology Diskstation have network routes and access controls that allow SSH traffic.
+ Hypervisor is set up on the Synology Diskstation and configured to use Dropbox
  + Or other offsite storage 
+ There should be a backup folder in the main volume of the Synology with a home assistant subfolder
  + `/volume1/Backups/HomeAssistant/`

## Set up

### Generate A Key Pair

A public/private keypair is needed for the remote backup addon (it's also just a good idea). This is best done (saved and backed up) not on the synology.
```bash
ssh-keygen -t rsa -b 4096 -C "hass_backup"
```

### Synology User

At the time of this writing the latest version of the DSM is 6.2.1-23824 and only users in the administrator group are able to SSH/SCP. The user is going to be as locked down as possible. There are work-arounds to allow SSH from non-admin users but as my NAS has no public footprint, I took the easy route.

1. From The Users section of the DSM Control Panel select Create <br>
[<img src="images/updates/3.3-1_user-creation.png" width=500 height=318 alt="User creation screen from the Synology DSM">](images/updates/3.3-1_user-creation.png)
1. Make sure the user is in the admin group or you won't be able to use SSH/SCP <br>
[<img src="images/updates/3.3-2_groups.png" width=500 height=144 alt="Group Management screen from the Synology DSM">](images/updates/3.3-2_groups.png)
1. The user needs access to two folders: the one where backups are being sent and the `homes` directory. If the homes directory doesn't exist it will be created in a later step then it can be given read/write access here. <br>
[<img src="images/updates/3.3-3_folder-permissions.png" width=500 height=135 alt="User permissions screen from the Synology DSM">](images/updates/3.3-3_folder-permissions.png)
1. Deny all access to applications <br>
[<img src="images/updates/3.3-4_applications.png" width=500 height=121 alt="User application access screen from the Synology DSM">](images/updates/3.3-4_applications.png)

### Synology SSH/SCP

1. If SSH isn't otherwise on it needs to be enabled. <br>
[<img src="images/updates/3.3-5_ssh.png" width=500 height=287 alt="SSH enabling">](images/updates/3.3-5_ssh.png)
1. Make note of the port.
2. In the advanced tab of the Users section of the control panel, scroll to the bottom and enable home directories. <br>
[<img src="images/updates/3.3-6_home-directory.png" width=500 height=288 alt="SSH enabling">](images/updates/3.3-6_home-directory.png) 
    1. If the user home directories weren't previously enabled remember to give the `hass_backup` user read/write permissions in the Synology DSM User Control Panel.
1. Change the home directory in `/etc/passwd` to be the `homes` directory that the Synology created when home directories were enabled. SSHing in using the synology user is now possible, but there will be an error about not being able chdir into your home directory. This error won't prevent fixing of the problem.
    ```bash
    sudo vim /etc/passwd
    ```
   1. Change `/var/services/homes/hass_backup` to `/volume1/homes/hass_backup`
   2. I suspect this would be unnecessary if I had enabled home directories before enabling SSH or creating the hass_backup user but I was disinclined to go back and unwind everything to find out.
2. `chmod 0750 /volume1/homes/hass_backup`
3. At this point it should be possible to ssh into the synology using the hass_backup user's password (without any errors).
    ```bash
    ssh hass_backup@<synology ip address>:2222
    ```

#### Enable Public Key Authentication

While logged into the Synology:

1. `sudo vim /etc/ssh/sshd_config`
1. Uncomment these 3 lines
    ```bash
    #RSAAuthentication yes
    #PubkeyAuthentication yes
    #AuthorizedKeysFile .ssh/authorized_keys
    ```
1. Restart the ssh service
    ```bash
    sudo synoservicectl --reload sshd
    ```
1. `mkdir ~/.ssh`
1. `chmod 0750 ~/.ssh`
1. `vim ~/.ssh/authorized_keys`
   1. Paste the contents of the public key generate above into a new line of this file.
1. At this point it should be possible to ssh into the synology without entering a password.
    ```bash
    ssh -i <location of private key> hass_backup@<synology ip address>:2222
    ```

### Hass&#46;io remote backup plugin

1. Add the repository and install the add-on [per its instructions](https://github.com/mr-bjerre/hassio-remote-backup).
1. Configure it with the everything that was just set up. <br>
[<img src="images/updates/3.3-7_remote-backup-config.png" width=500 height=724 alt="SSH enabling">](images/updates/3.3-7_remote-backup-config.png)

At this point it should be able to test that backups are being sent to the Synology via the Developer Tools Service panel. It will take a few minutes to perform the backup after the service call is made. <br>
[<img src="images/updates/3.3-8_service-test.png" width=500 height=339 alt="SSH enabling">](images/updates/3.3-8_service-test.png)

### Automation

This automation is taken directly from the remote backup add-on docs. The time was changed and the id was added.

```yaml
- id: daily-backup
  alias: Daily Backup at 00:30
  trigger:
    platform: time
    at: '00:30:00'
  action:
  - service: hassio.addon_start
    data:
      addon: ce20243c_remote_backup
```

### Hyper Backup

The hyper backup job is pretty simple. Backup the `HomeAssistant` folder and the MariaDB application (which at the time of this writing is only used by Home Assistant).

1. Create a new "data backup task" with Dropbox as its destination. <br>
[<img src="images/updates/3.3-9_create-backup-task.png" width=500 height=316 alt="SSH enabling">](images/updates/3.3-9_create-backup-task.png)
1. A new browser window will open to grant Hyper Backup dropbox permissions. Allow them.
1. Select the Dropbox folder to send to (`SynoBackups`) and what the and what to call within that folder (`HomeAssistant`). <br>
[<img src="images/updates/3.3-10_dropbox-setup.png" width=500 height=240 alt="SSH enabling">](images/updates/3.3-10_dropbox-setup.png)
1. Select the Synology folder to back up from the "Data Backup" screen. `Backups > HomeAssistant`
1. Select the MariaDB 10 from the "Application Backup" screen.
1. Set the backup task settings. <br>
[<img src="images/updates/3.3-11_task-settings.png" width=500 height=426 alt="SSH enabling">](images/updates/3.3-11_task-settings.png)
    1. The password for this backup is stored in my password manager.
    1. At the end of the wizard you will be prompted to have the backup's encryption key. The backup can be accessed using either the password or the key. If both are kept safe then at lest one should be available when needed.
    1. I chose a Hyper Backup time sufficiently after my Home Assistant backup automation.
1. Choose a rotation schedule. I keep a smart rotation with 128 versions.
1. At the end of the wizard, after saving the backup's encryption key, there is an option to back up now.
   1. This will be the last thing to test.
   1. Note: Backing up Maria DB will make it briefly unavailable.