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
### Step 3. Yaw Rate

The yaw rate is calculated using the turning circle diameter from Step 2 and the current forward water-relative velocity of the boat.

First, the circumference of the turning circle is calculated:

$$ C=\pi D $$

The time required to complete one revolution is calculated by dividing the circumference by the forward velocity:

$$ t_{\mathrm{rev}}=\frac{C}{u}=\frac{\pi D}{u} $$

Since one complete revolution is 360 degrees, the yaw rate in degrees per second is:

$$ r_{\deg}=\frac{360}{t_{\mathrm{rev}}}=\frac{360u}{\pi D} $$

Converting the yaw rate to radians per second:

$$ r=\frac{2u}{D} $$

where $r$ is the yaw rate in rad/s, $u$ is the forward water-relative velocity in m/s, and $D$ is the turning circle diameter in meters.

If either the rudder command or forward velocity is zero, the yaw rate is set to zero.

[Lines 100–117](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L100-L117)

```cpp
// return yaw rate in deg/sec given a steering input (in the range -1 to +1) and speed in m/s
float Sailboat::get_yaw_rate(float steering, float speed) const
{
    float rate = 0.0f;
    if (is_zero(steering) || (!skid_steering && is_zero(speed))) {
        return rate;
    }

    if (is_zero(speed) && skid_steering) {
        rate = steering * M_PI * 5;
    } else {
        float d = get_turn_circle(steering);
        float c = M_PI * d;
        float t = c / speed;
        rate = 360.0f / t;
    }
    return rate;
}
```
### Step 4. Heading Update

The new heading of the boat is calculated by multiplying the yaw rate by the simulation time step and adding the result to the heading from the previous simulation step.

For planar motion, the rate of change of heading is equal to the yaw rate.

$$ \dot{\psi}=r $$

The change in heading during a simulation time step is:

$$ \Delta\psi=r_k\Delta t $$ 

The new heading is therefore:

$$ \psi_{k+1}=\psi_k+r_k\Delta t $$

where $\psi_k$ is the current heading, $\psi_{k+1}$ is the new heading, $r_k$ is the current yaw rate in rad/s, and $\Delta t$ is the simulation time step in seconds.

[Lines 258–265](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L258-L265)

```cpp
    // yaw rate in degrees/s
    float yaw_rate = get_yaw_rate(steering, speed);

    gyro = Vector3f(0,0,radians(yaw_rate)) + wave_gyro;

    // update attitude
    dcm.rotate(gyro * delta_time);
    dcm.normalize();
```

The new orientation is stored and used during the next simulation step.

## Final Yaw Model

Combining the equations from the previous steps, the yaw rate of the motorboat is calculated using the forward velocity and turning circle diameter from Step 3.

$$ r=\frac{2u}{D} $$

From Step 2, the turning circle diameter is:

$$ D=D_{\min}\frac{\sin(\theta_{\max})}{\sin(\delta_R\theta_{\max})} $$

Substituting the turning circle diameter into the yaw rate equation gives the final yaw rate model:

$$ \boxed{r=\frac{2u\sin(\delta_R\theta_{\max})}{D_{\min}\sin(\theta_{\max})}} $$

From Step 4, the new heading of the boat is:

$$ \psi_{k+1}=\psi_k+r_k\Delta t $$

Substituting the yaw rate equation into the heading update equation gives the final discrete heading model:

$$ \boxed{\psi_{k+1}=\psi_k+\frac{2u_k\sin(\delta_{R,k}\theta_{\max})}{D_{\min}\sin(\theta_{\max})}\Delta t} $$

| Variable | Description | Units |
|---|---|---|
| $r$ | Yaw rate | rad/s |
| $u$ | Forward water-relative velocity | m/s |
| $\delta_R$ | Normalized rudder command | Dimensionless |
| $\theta_{\max}$ | Maximum rudder angle | rad |
| $D_{\min}$ | Minimum turning circle diameter | m |
| $\psi_{k+1}$ | New heading | rad |
| $\psi_k$ | Current heading | rad |
| $u_k$ | Current forward velocity | m/s |
| $\delta_{R,k}$ | Current normalized rudder command | Dimensionless |
| $\Delta t$ | Simulation time step | s |

Since the rate of change of heading is equal to the yaw rate, the continuous-time differential equation governing the heading of the motorboat is:

$$ \boxed{\frac{d\psi}{dt}=\frac{2u\sin(\delta_R\theta_{\max})}{D_{\min}\sin(\theta_{\max})}} $$

The continuous-time representation of the heading model is obtained by integrating the yaw rate over time:

$$ \boxed{\psi(t)=\psi(0)+\frac{2}{D_{\min}\sin(\theta_{\max})}\int_0^t u(\xi)\sin(\delta_R(\xi)\theta_{\max})d\xi} $$

where $\psi(0)$ is the initial heading of the boat and $\xi$ is the integration variable.

The yaw model is nonlinear due to the sinusoidal relationship between the rudder command and yaw rate, as well as the multiplication of forward velocity and the rudder-dependent term.

Unlike the speed model, the yaw rate is calculated directly from the current forward velocity and rudder command without integrating angular acceleration.

### Stock Motorboat Assumptions and Applicability to the Blackjack USV

- **The rudder angle is linearly proportional to the normalized rudder command.**

  The stock motorboat calculates the rudder angle by multiplying the normalized rudder command by the maximum rudder angle.

  In a physical USV, the servo and mechanical linkage geometry may introduce a nonlinear relationship between the rudder command and the actual rudder angle.

- **The rudder responds instantaneously to rudder commands.**

  The stock motorboat does not independently model the dynamics of the rudder servo.

  In a physical USV, the servo has a limited rotational speed and requires time to reach the commanded rudder angle.

- **The turning circle diameter depends only on the rudder angle.**

  The stock motorboat calculates the turning circle diameter using the rudder angle, maximum rudder angle, and minimum turning circle diameter.

  In a physical USV, the turning circle diameter may also depend on forward velocity, hull geometry, propeller flow, and hydrodynamic forces. 

- **Port and starboard turning characteristics are symmetric.**

  The stock motorboat calculates the same magnitude of turning circle diameter for equal rudder deflections in opposite directions.

  In a physical USV, propeller rotation, hull geometry, and rudder alignment may result in different turning characteristics between port and starboard.

- **The yaw rate responds instantaneously to changes in rudder angle and forward velocity.**

  The stock motorboat calculates the yaw rate directly without accounting for rotational inertia, yaw moments, or hydrodynamic damping.

  In a physical USV, angular acceleration and rotational inertia affect how quickly the boat reaches a new yaw rate.

- **The boat's motion is planar.**

  The heading model assumes that the rate of change of heading is equal to the yaw rate, neglecting roll, pitch, and wave-induced rotation.

  In a physical USV, these motions may affect the heading response and measured angular velocity.

- **Lateral hydrodynamic forces and sideslip are not independently modeled.**

  The stock motorboat applies centripetal acceleration to account for the change in direction of motion without independently calculating lateral hydrodynamic forces.

  In a physical USV, lateral motion, hull resistance, and rudder forces may affect both the turning response and forward velocity.
