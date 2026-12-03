# soup

`soup` stands for `Security Onion UPdater` and you can use it to update your Security Onion deployment.  

## SSH

!!! WARNING
    
    If you run `soup` via an [SSH](ssh.md) session and that [SSH](ssh.md) session terminates, then any processes running in that session would terminate. You should avoid leaving `soup` unattended especially if the machine you are SSHing from is configured to sleep after a period of time. You might also consider using something like screen or tmux so that if your [SSH](ssh.md) session terminates, the processes will continue running on the server.

## Production Deployments

!!! WARNING
    
    If you have a production deployment, we recommend that you test the upgrade process on a test deployment if possible before deploying to production.

## Updating

To update your Security Onion deployment, run the `soup` command with sudo:


	sudo soup

If necessary, `soup` will update itself and then ask you to run `soup` again. Once `soup` is fully updated, it will then check for other updates. This includes Security Onion version updates, Security Onion hotfixes, and operating system (OS) updates.

After running `soup` or rebooting a Security Onion node, it may take a few minutes for services to display an `OK` status on the [Grid](grid.md) screen. This may be due to the intial on-boot [Salt](salt.md) highstate running. If services do not appear to be fully up and running within 15 minutes, try running the following command:


	sudo so-checkin

## Security Onion Version Updates

When we release a new version of Security Onion, we update the [Release Notes](release-notes.md) section and publish a blog post to <https://blog.securityonion.net>. You'll want to review these for any relevant information about the individual updates. 

If `soup` finds a full version update, then it will update the Security Onion version in `/etc/soversion`, all [Salt](salt.md) code, and all [Docker](docker.md) images.

`soup` automatically keeps the previous version of [Docker](docker.md) images. These older unused [Docker](docker.md) images will be automatically removed at the next version update. If you need to remove these older [Docker](docker.md) images immediately, first verify that the upgrade completed successfully and that everything is working properly. You could then remove the older images individually or all at once using a command like:


	sudo docker system prune -a

However, please note that this an aggressive option and you should exercise caution if you have any non-standard [Docker](docker.md) images or configuration. You may want to test it on a test system first.

## Security Onion Hotfixes

`soup` checks for Security Onion hotfixes. Hotfixes typically include updates to the [Salt](salt.md) code and small configuration changes that do not warrant a full version update. This does not include Docker images since that would require a full version update. 

After applying a hotfix, you may notice that the Security Onion version in `/etc/soversion` stays the same. The application of the hotfix is tracked on the manager in the `/etc/sohotfix` file.

## InfluxDB

InfluxDB will be removed in a future release of Security Onion, and every grid needs to store its metrics in [PostgreSQL](postgresql.md) before then. On a version update (not a hotfix), `soup` checks the Telegraf output setting before it stops or changes anything. See [Telegraf output selector](postgresql.md#telegraf-output-selector) for what each output does.

### Grids on INFLUXDB or BOTH

If the output is `INFLUXDB` or `BOTH`, `soup` explains that InfluxDB is going away and asks whether to switch the grid to `POSTGRES` now. The default answer is no.

- If you switch, the upgrade moves Telegraf to PostgreSQL, then removes InfluxDB from the manager and deletes all of its data. Existing InfluxDB metrics are not copied to PostgreSQL. This can't be undone, and changing the output back afterwards is not supported. InfluxDB's alarm checks are deleted too; see [Adding Recommended Alarms](grid.md#adding-recommended-alarms) to set up alarms for the PostgreSQL metrics.
- If you stay, the output is left as it is: `INFLUXDB` stays `INFLUXDB` and `BOTH` stays `BOTH`.

`soup` asks again on every version update until the grid is on `POSTGRES`. It doesn't offer `BOTH`, which you can still choose in [Administration](administration.md) --> Configuration --> telegraf --> output.

On a grid already on 3.1.0 or later, if any node doesn't have its PostgreSQL credentials yet, `soup` skips the question and lists those nodes at the end of the run. Add the credentials with `so-telegraf-cred add` and the question returns at the next version update. Grids upgrading from a release before 3.1.0 are still asked, and if you switch, `soup` creates every node's PostgreSQL credentials during the upgrade.

With `-y`, `soup` doesn't ask and changes nothing. It notes at the end of the run that InfluxDB will be removed in a future release and that setting the output to `POSTGRES` in Configuration switches the grid and deletes InfluxDB's data.

### Grids on POSTGRES that still have InfluxDB

A grid that was switched to `POSTGRES` before this behavior existed may still have InfluxDB and its old data on the manager. The upgrade deletes them. `soup` warns you first and shows how much data would be deleted:

- To go ahead, continue at the prompt.
- To keep the data, exit `soup` at the prompt. Nothing has been stopped or changed at that point, so you can export what you need and then run `soup` again.

!!! WARNING

    `sudo soup -y` never deletes InfluxDB on its own. On a `POSTGRES` grid that still has InfluxDB, it exits before stopping or changing anything and explains how to proceed. Its exit code is still `0`, so check the output of automated runs.

To continue, do one of the following:

- Run `sudo soup` without `-y` and answer the warning.
- Run `sudo soup -y --deletes-accepted` (see [Accepting deletions in unattended runs](#accepting-deletions-in-unattended-runs)).
- Remove InfluxDB yourself (see [Removing InfluxDB manually](#removing-influxdb-manually)), then run `sudo soup -y` again.

### POSTGRES grids without manager credentials

On a grid whose output is `POSTGRES`, `soup` exits before it stops or changes anything if the manager doesn't have its Telegraf PostgreSQL credentials. This happens with or without `-y`, and whether or not InfluxDB is still on the manager. Add the manager's credentials, then run `soup` again:

```bash
sudo so-telegraf-cred add <manager_minion_id>
```

### Accepting deletions in unattended runs

The `--deletes-accepted` option, used together with `-y`, tells an unattended `soup` that you accept this upgrade deleting InfluxDB and all of its data:


	sudo soup -y --deletes-accepted

The `soup` already installed on your grid doesn't know `--deletes-accepted`. If you give the option before `soup` has updated itself, it exits with a usage error. On the first upgrade to this release, run `sudo soup -y` once: `soup` updates itself and then stops at the InfluxDB check. Then run `sudo soup -y --deletes-accepted`.

The option doesn't change any setting. On an `INFLUXDB` or `BOTH` grid it does nothing, and the output stays as it is. Without `-y` it has no effect either: an interactive `soup` still shows the warning and waits for your answer. When the upgrade has deleted InfluxDB, `soup` says so at the end of the run.

### Removing InfluxDB manually

To remove InfluxDB yourself before an unattended upgrade, run the following on the manager. If you want to keep any of InfluxDB's data, save it first.

1. Disable InfluxDB in the manager's pillar. Without this, the scheduled highstate of the installed release starts InfluxDB again before `soup` runs:

    ```bash
    sudo so-yaml.py replace /opt/so/saltstack/local/pillar/minions/<manager_minion_id>.sls influxdb.enabled false
    ```

2. Remove the InfluxDB container:

    ```bash
    sudo docker rm -f so-influxdb
    ```

3. Delete the contents of InfluxDB's data and configuration directories:

    ```bash
    sudo find /nsm/influxdb /opt/so/conf/influxdb -mindepth 1 -delete
    ```

4. Run the upgrade:

    ```bash
    sudo soup -y
    ```

## OS Updates

In addition to Security Onion docker image updates, `soup` also checks for missing OS updates and asks if you want to install them.

### Automatic OS Updates

You can configure automatic OS updates by going to [Administration](administration.md) --> Configuration --> patch.

![Image](images/config-item-patch.png)

### Holding OS Updates

If you would like to prevent certain packages from being upgraded automatically (commonly referred to as "locking" or "holding" packages), then you can do that via the `hold` setting. The most frequent use case is holding the kernel to prevent frequent system reboots. To hold a package, add the package name to the `hold` list in [Administration](administration.md) --> Configuration --> versionlock --> hold.

![Image](images/config-item-versionlock.png)

## Local Configurations

`soup` will check for local configurations in `/opt/so/saltstack/local/` that may cause issues and flag them with the message `Potentially breaking changes found in the following files`. Please examine the output of `soup` and review any local configurations for possible issues.

## Log

If `soup` displays any errors, you can check `/root/soup.log` for additional clues.

## Airgap

To update an [Airgap](airgap.md) deployment, you'll need to get the latest ISO image to the airgapped manager and then run `soup` which will ask where to find it:

- burn the latest ISO image to a DVD and insert it in the DVD drive of the manager (example: `/dev/cdrom`)
- flash the ISO image to a USB drive and connect that USB drive to the manager (example: `/dev/sdb`)
- simply copy the ISO file itself to the manager (example: `/home/YourUser/securityonion-3.X.Y-YYYYMMDD.iso`)

Instead of waiting for soup to prompt for the location, you can also specify the path on the command line using the `-f` option. For example (change this to reflect the actual path to the ISO file or disk device containing the ISO media):


	sudo soup -y -f /home/YourUser/securityonion-3.X.Y-YYYYMMDD.iso
	
## Elastic

If `soup` updated to a new version of the Elastic stack, then you'll want to go to [Elastic Fleet](elastic-fleet.md) and:

- drill into each of your active agent policies, check the Agent Binary Download setting, and adjust if necessary for your deployment
- check for any integrations that need to be upgraded
- check for any agents that need to be upgraded (Grid node agents should automatically upgrade so you should just need to look for any additional endpoint agents that you've deployed)

## Kibana

After `soup` completes, if [Kibana](kibana.md) says `Kibana server is not ready yet` even after waiting a few minutes for it to fully initialize, then take a look at the Diagnostic Logging section of the [Kibana](kibana.md) page.

If Kibana loads but the dashboards display errors that they didn't before the upgrade, first shift-reload your browser to make sure there are no cache issues. If that doesn't resolve the issue, then you may need to reload the dashboards on your manager:


	sudo rm /opt/so/state/kibana_*.txt
	sudo salt-call state.apply Kibana.so_savedobjects_defaults -l info queue=True

## Automation

`soup` can be automated as follows:


	sudo soup -y

This will make `soup` proceed unattended, automatically answering `yes` to any prompt.  If you have an airgap installation, you can specify the path to the ISO image using the `-f` option as follows:


	sudo soup -y -f /home/user/securityonion.iso

On a grid whose Telegraf output is `POSTGRES` and that still has InfluxDB, `soup -y` exits without upgrading unless you also give `--deletes-accepted`. On a `POSTGRES` grid whose manager has no Telegraf PostgreSQL credentials, `soup -y` stops as well. See [InfluxDB](#influxdb).
	
## Errors

### Data failed to compile

Occasionally, `soup` may output a `Data failed to compile` error that says something like `Rendering SLS failed: Jinja variable 'None' has no attribute`. In most cases, this error corrects itself on the next [Salt](salt.md) run.

### Pillars and sls files

`soup` will check [Salt](salt.md) pillars to make sure they can be rendered. If not, it will output a message like this:


	There is an issue rendering the manager's pillars. Please correct the issues in the sls files mentioned below before running SOUP again.

This usually means that somebody has modified the [Salt](salt.md) sls files and introduced a typo. 

### Downloading images

As `soup` is downloading container images, it may encounter errors if there are Internet connection issues or if the disk runs out of free space. Once you've resolved the underlying condition, you can manually refresh your container images using `so-docker-refresh`.

### Docker Registry

If you see errors relating to `so-dockerregistry` ([Docker](docker.md) Registry), then please take a look at the following discussions to see if your symptoms match and if their solutions may help you:

<https://github.com/Security-Onion-Solutions/securityonion/discussions/12078>

<https://github.com/Security-Onion-Solutions/securityonion/discussions/12635>

### Highstate already running

Here are some other errors that you may see when running `soup`:


    local:
        Data failed to compile:
    ----------
        Rendering SLS 'base:common' failed: Jinja variable 'list object' has no attribute 'values'
        
and/or


    There is a problem downloading the so-xyz:3.X.Y image. Details: 
    gpg: Signature made Thu 18 Feb 2021 02:26:10 PM UTC using RSA key ID FE507013 gpg: BAD signature from "Security Onion Solutions, LLC <info@securityonionsolutions.com>"
    
If you see these errors, it most likely means that a salt highstate process was already running when `soup` began. You can wait a few minutes and then try `soup` again. Alternatively, you can run `sudo so-checkin` and wait for it to complete before running `soup` again.

## Distributed deployments

If you have a distributed deployment with a manager node and separate sensor nodes and/or search nodes, you **only** need to run `soup` on the manager. Once `soup` has completed, other nodes should update themselves at the next [Salt](salt.md) highstate (typically within 15 minutes).

!!! WARNING
    
    Just because the update completed on the manager does NOT mean the upgrade is complete on other nodes in the grid. Do not manually restart anything until you know that all the search nodes and heavy nodes are updated.
    
    Each minion is on a random 15 minute check-in period and things like network bandwidth can be a factor in how long the actual upgrade takes. If you have a heavy node on a slow link, it is going to take a while to get the containers to it. Depending on what changes happened between the versions, [Elasticsearch](elasticsearch.md) might not be able to talk to said heavy node until the update is complete.
    
    If it looks like you're missing data after the upgrade, please avoid restarting services and instead make sure at least one search node has completed its upgrade. The best way to do this is to run `sudo so-checkin` from a search node and make sure there are no errors. Typically if it works on one node it will work on the rest. Sensor nodes are less complex and will update as they check in so you can monitor those from the [Grid](grid.md) section of [SOC](security-onion-console.md).

When you run `soup` on the manager, it does the following:

- Checks to see if it is running on a manager.
- Checks to see if the grid is in [Airgap](airgap.md) mode. If so, it will then ask for the location of the ISO or mount point.
- Checks to see if we're running the latest version of `soup`. If not, it will put the latest in the correct place and ask you to re-run `soup`.
- Compares the installed version with what is available on github or the ISO image.
- Checks to see if [Salt](salt.md) needs to be updated (more on this later).
- Downloads the new [Docker](docker.md) images or, if airgap, copies them from the ISO image.
- Stops the [Salt](salt.md) master and minion and restarts it in a restricted mode. This mode only allows the manager to connect to it so that we make sure the manager is done before any of the minions are updated.
- Updates [Salt](salt.md) if necessary. This will cause the master and minion services to restart but still in restricted mode.
- Makes any changes to pillars that are needed such as adding new settings or renaming values. This varies from release to release.
- If the grid is in [Airgap](airgap.md) mode, then it copies the latest ET Open rules and yara rules to the manager.
- The new [Salt](salt.md) code is put into place on the manager.
- Runs a highstate on the manager which is the actual upgrade where it will use the new [Salt](salt.md) code and [Docker](docker.md) containers.
- Unlocks the [Salt](salt.md) master service and allows minions to connect again.
- Issues a command to all minions to update [Salt](salt.md) if necessary. This is important to note as it takes time to to update the [Salt](salt.md) minion on all minions. If the minion doesn't respond for whatever reason, it will not be upgraded at this time. This is not an issue because the first thing that gets checked when a minion talks to the master is if [Salt](salt.md) needs to be updated and will apply the update if it does.
- Nodes connect back to the manager and actually perform the upgrade to the new version.
