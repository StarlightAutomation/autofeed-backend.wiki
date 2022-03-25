### Where is the dashboard?

`http://<hostname-or-ip>:3000`, where `hostname-or-ip` is the hostname or IP address of your host device. This can be [set during installation](https://github.com/StarlightAutomation/autofeed-backend/wiki/Installing#flashing-os-image-using-raspberry-pi-imager), and the IP assignment can be found in most router dashboards.

### My schedules are in the wrong timezone

You should set your host timezone during installation. You can SSH into your host and edit/create the file `/etc/timezone`, where you may specify the timezone. After this you should [run a container update](https://github.com/StarlightAutomation/autofeed-backend/wiki/Updating).

### My schedules aren't running at the right time

Is it possible they're [in the wrong timezone](#my-schedules-are-in-the-wrong-timezone)?