# ROS 2 APT Warning: Repository Configured Multiple Times

## Problem

While running the following command:

```bash
sudo apt update
```

The terminal shows warnings like:

```
W: Target Packages (main/binary-amd64/Packages) is configured multiple times in 
/etc/apt/sources.list.d/ros2-latest.list:1 and /etc/apt/sources.list.d/ros2.list:1
```

The warning may repeat for multiple targets such as:

- Packages
- Translations
- DEP-11
- CNF commands

---

## Cause

The ROS 2 repository is added **twice** in the APT sources.

Files involved:

```
/etc/apt/sources.list.d/ros2.list
/etc/apt/sources.list.d/ros2-latest.list
```

Example content:

```
deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu noble main
```

```
deb http://packages.ros.org/ros2/ubuntu noble main
```

Both entries point to the **same ROS 2 repository**, causing `apt` to load it twice and display warnings.

---

## Verify the Issue

Run:

```bash
cat /etc/apt/sources.list.d/ros2.list
cat /etc/apt/sources.list.d/ros2-latest.list
```

If both files contain the ROS 2 repository, the duplication is confirmed.

---

## Solution

Remove the duplicate repository file:

```bash
sudo rm /etc/apt/sources.list.d/ros2-latest.list
```

Then update the package lists:

```bash
sudo apt update
```

---

## Expected Result

The warnings should disappear and the output should look like:

```
Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
Hit:2 http://packages.ros.org/ros2/ubuntu noble InRelease
Reading package lists... Done
```

---

## Recommendation

Keep the repository file that uses the **signed keyring**:

```
/etc/apt/sources.list.d/ros2.list
```

This is the **recommended and secure configuration** for ROS 2 repositories.

---

## Environment

- Ubuntu 24.04 (Noble)
- ROS 2
- APT Package Manager
