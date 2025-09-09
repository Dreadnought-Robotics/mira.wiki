# ISSUES

## Workspace / Building

**Building a single package**:
Do this when some package is failing to build and stopping something like the control master from working

```
colcon build --packages-select=<package-name>
```

# TIPS & TRICKS

## Networking

**To connect your laptop to the raspberry pi**, open the computer's ethernet configuration and configure it something like this \
<img alt="image" src="https://github.com/user-attachments/assets/7e9fc099-5647-4ad1-882e-9273de522935" /> 

Use your own random number after `192.168.2.` and not `41` (That's mine)

**To simplify ssh connections to the device**, (This is for RPI / JETSON) Install `avahi-daemon` and enable the `avahi` service, This should allow you to connect to the device using a command like this
```
ssh <username>@<hostname>.local
# example:
# ssh dntpi@dntpi.local
```

**To allow X11 windows to pass through an SSH connection**, Use your ssh like this
```
ssh -X dntpi@192.168.2.3
# Note the -X that you need
```