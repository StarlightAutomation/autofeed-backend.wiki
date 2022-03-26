## Software Overview

The DIYAutoFeed OS is responsible for running the applications that control the reservoir and its related devices. The OS is intended to run on a platform such as a Raspberry Pi. Docker images for the client and server are available for both `amd64` and `arm64` architectures.

The OS is divided into 3 main components:
1. Base OS - running a modified Raspbian image
2. Server Docker Container - a docker container running the `autofeed-server` image
3. Client Docker Container - a docker container running the `autofeed-client` image

The applications (server and client) themselves are run in Docker. This is to help facilitate easy app updates via `docker pull` and container restarts. The Base OS is solely responsible for running the Docker daemon and ensuring that both app containers are online.

# The Dashboard

When installing the OS on your device, you should be sure to [set a hostname](https://github.com/StarlightAutomation/autofeed-backend/wiki/Installing#flashing-os-image-using-raspberry-pi-imager). This hostname is where you can access the dashboard from. If your network does not support multicast/bonjour/zeroconf, then you will need to access your dashboard by IP address. The IP address of the device can be found in most router DHCP dashboards.

The dashboard is located at `http://<hostname-or-ip>:3000`.

![image](https://user-images.githubusercontent.com/44447928/160247524-4897c3ca-008c-43e4-ac10-3f98666e04d4.png)

### Current Status

The `Current Status` section shows the current device relay status as well as the current date and time. This section will update as the devices are toggled.

![image](https://user-images.githubusercontent.com/44447928/160247576-39524d29-f221-455f-921e-c93730960dc1.png)

### Day Selection

The system operates on a day-by-day basis, where you may configure a schedule for a single day for each day of the week. Clicking on one of the days here will pull up the schedule configuration for that day. By default the selected day is the current day; for example if today is `Monday`, then `Monday` is selected by default.

![image](https://user-images.githubusercontent.com/44447928/160247624-b51919e6-a27a-4ffa-b0ff-62a6daf1f313.png)

### Schedule Configuration

The schedule configuration section allows you to configure a schedule for the currently selected day. You may specify a time range that the schedule should run for as well as the desired device states for that time range. You can also control whether or not the schedule is enabled for that day.

![image](https://user-images.githubusercontent.com/44447928/160247661-9eaec1f6-0c89-4e7b-a3b2-336608fdb3bc.png)

# Schedule Configuration
The schedule configuration section allows you to configure the schedule for the currently selected day.

#### Enabled
![image](https://user-images.githubusercontent.com/44447928/160247723-d37d8328-55d9-431b-ac93-6f0fd531b705.png)

Controls whether or not the schedule is enabled. If the schedule is not enabled, then the system will not execute the states that are specified in the schedule.

#### Start Time / End Time
![image](https://user-images.githubusercontent.com/44447928/160247761-28a4d798-9452-4c64-b925-da6c9c8244ab.png)

Sets the time range that the schedule should run for. This time range should be set **in your timezone**. Both start and end times are 1-second resolution: meaning you can control the timeframe down to the second.

#### States
![image](https://user-images.githubusercontent.com/44447928/160247820-21b924d1-50d3-4984-b91c-ed35e901ce6e.png)

Sets the desired state for each device in the schedule.

**Include:** whether or not to include the device in the schedule at all. If this option is disabled, then the system won't even look at the current device state when running the schedule.

**State:** the desired device state: on or off. If `include` is enabled and `state` is set to `off`, then the device will be turned off when the schedule runs. If `include` is enabled and `state` is set to `on`, then the device will be turned on when the schedule runs. If `include` is disabled, nothing will happen to that device when the schedule runs.