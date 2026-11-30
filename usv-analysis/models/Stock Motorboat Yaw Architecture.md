# Stock Motorboat Yaw Architecture

ArduPilot's stock motorboat yaw motion is defined in [SIM_Sailboat.cpp](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp) and [SIM_Sailboat.h](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.h).

Unlike the speed model, which is based on Newton's Second Law of Motion, the yaw model is based on the geometry of the boat's turning circle. The yaw rate is calculated using the forward velocity and rudder angle rather than calculating the rotational moments acting on the boat.

[Lines 43–52](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L43-L52) contain the two main physical parameters used in the yaw model.

| Parameter | Value | Comment |
|---|---|---|
| steering_angle_max | 35° | Stock maximum rudder angle. Replace with the Blackjack's maximum rudder angle, measured on the bench. |
| turning_circle | 1.8 m | Stock minimum turning circle diameter. Replace with the Blackjack's full-rudder turning circle diameter, measured on the water. |

```cpp
Sailboat::Sailboat(const char *frame_str) :
    Aircraft(frame_str),
    sail_area(1.0),
    steering_angle_max(35),
    turning_circle(1.8)
{
    motor_connected = (strcmp(frame_str, "sailboat-motor") == 0);
    skid_steering = strstr(frame_str, "skid") != nullptr;
    lock_step_scheduled = true;
}
```

## Yaw Architecture

The yaw rate is calculated using the relationship between the forward velocity and the turning radius of the boat.

$$ r=\frac{u}{R} $$

where $r$ is the yaw rate in rad/s, $u$ is the forward water-relative velocity in m/s, and $R$ is the turning radius in meters.

Since the stock motorboat uses the turning circle diameter instead of the radius:

$$ r=\frac{2u}{D} $$

where $D$ is the turning circle diameter in meters.

The steps below show where each term comes from:
