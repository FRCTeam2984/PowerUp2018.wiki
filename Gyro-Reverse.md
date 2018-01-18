Let's just say you accidentally put the gyroscope on backwards. Now, you need to fix it. To do this, change the 'constants' file in the folder /home/lvuser on the robot to have an entry with GYRO_MODIFIER with value -1. Like this:
```json
{
    "GYRO_MODIFIER":-1
}
```
Save it, restart the code base from the robot's control panel, and you should be good to go