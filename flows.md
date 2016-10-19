# Use Cases

## Teacher
* Attach device to student
  * student must not have a device associated
* Detach device to student
* Marks device as lost
* Marks device as broken
* Receives notification low battery/change battery
* Receives notification missing device
* Received notification swap device

## Administrator
* Create a class
* Add a student to a class
* Add a device to a school
* Register a device

# Detailed

## Registering a new device

1. Get device_id from admin site
1. Create a new user on fitbit.com, with user `fb4schl+device{device_id:04}@gmail.com`
1. Register the device on account_id
1. Write the device_id on the device
1. Configure the account settings
1. On admin site click on auth URL
1. Admin site adds device to `devices`


## Updating Device Stats
1. Log into FB.com and collect
  *  lastSyncTime
  *  battery
  *  steps
  *  minutesLightlyActive
  *  minutesFairlyActive
  *  minutesVeryActive
1. Check battery and check if battery warning should be issued
  * t1 = timestamp(HIGH)
  * t2 = timestamp(MEDIUM)
  * t3 = timestamp(LOW)
  * if now > t3 + ((t2-t1)/2 + (t3-t2)/2)/2:
    *  generate alert
1. Check synced state
  *  if now - last_sync < 2d -> OK
  *  if now - last_sync < 1w ** now - last_seen < 2.5d -> GOOD
  *  if now - last_sync > 1w ** now - last_seen < 1w -> WARN
  *  if now - max(last_sync,last_seen) > 1w -> LOST
