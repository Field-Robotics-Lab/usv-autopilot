# Stock Motorboat Yaw Architecture

ArduPilot's stock motorboat yaw motion is defined in [SIM_Sailboat.cpp](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp) and [SIM_Sailboat.h](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.h).

The yaw model is based on the geometry of the boat's turning circle.

[Lines 43–52](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L43-L52) contain the two main physical parameters used in the yaw model.

| Parameter | Value | Comment |
|---|---|---|
| steering_angle_max | 35° | Stock maximum rudder angle. |
| turning_circle | 1.8 m | Stock minimum turning circle diameter. |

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

### Step 1. Rudder Angle

$$ \theta_R=\delta_R\theta_{\max} $$

where $\theta_R$ is the rudder angle, $\theta_{\max}$ is the maximum rudder angle, and $\delta_R$ is the normalized rudder command from -1 to +1.

The rudder angle is calculated by multiplying the normalized rudder command by the maximum rudder angle. 

This calculation is performed directly inside the `get_turn_circle()` function.

[Lines 91–98](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L91-L98)

```cpp
// return turning circle (diameter) in meters for steering angle proportion in the range -1 to +1
float Sailboat::get_turn_circle(float steering) const
{
    if (is_zero(steering)) {
        return 0;
    }
    return turning_circle * sinf(radians(steering_angle_max)) / sinf(radians(steering * steering_angle_max));
}
```
### Step 2. Turning Circle Diameter

$$ D=D_{\min}\frac{\sin(\theta_{\max})}{\sin(\theta_R)} $$

where $D$ is the turning circle diameter, $D_{\min}$ is the minimum turning circle diameter, $\theta_{\max}$ is the maximum rudder angle, and $\theta_R$ is the current rudder angle.

Substituting the rudder angle equation from Step 1:

$$ D=D_{\min}\frac{\sin(\theta_{\max})}{\sin(\delta_R\theta_{\max})} $$

The sign of the calculated diameter determines the direction of the turn.

[Lines 91–98](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L91-L98)

```cpp
// return turning circle (diameter) in meters for steering angle proportion in the range -1 to +1
float Sailboat::get_turn_circle(float steering) const
{
    if (is_zero(steering)) {
        return 0;
    }
    return turning_circle * sinf(radians(steering_angle_max)) / sinf(radians(steering * steering_angle_max));
}
```

