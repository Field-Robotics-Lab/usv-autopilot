# Stockboat Physics

ArduPilot's stock motorboat used for SITL and HIL simulations is defined in two files:
[SIM_Sailboat.cpp](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp)
and [SIM_MotorBoat.h](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_MotorBoat.h).
The boat mass is not set in any of those files, it is a fixed constant in [SIM_Sailboat.h](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.h).
The motorboat itself, SIM_MotorBoat.h has no physics of its own. It reuses the sailboat, SIM_Sailboat.cpp physics while 
turning the motor on and removing the sail. 

[SIM_Sailboat.cpp](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L43C1-L52) and [SIM_Sailboat.h](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.h) contain various important parameters: 

| Parameter | Value | Comment |
|---|---|---|
| mass | 2 kg | Stock value, not based on a real boat. Replace with the Blackjack's weighed mass. |
| steering_angle_max | 35° | Stock value, not based on a real boat. Replace with the Blackjack's maximum rudder angle, measured on the bench. |
| turning_circle | 1.8 m | Stock value, not based on a real boat. Replace with the Blackjack's full-rudder turning circle, measured on the water. |
| sail_area | 1.0 | Set to 0 by `SIM_MotorBoat.h`. Not used in the Blackjack model. |
| motor_connected | false | Set to true by `SIM_MotorBoat.h`. Kept in the Blackjack model. |

``` cpp
const float mass = 2.0f;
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
[SIM_MotorBoat.h Lines 26-33](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_MotorBoat.h#L26-L33) connects the motor and sets the Sail area to zero. 
``` cpp
  a MotorBoat simulator. We re-use SailBoat but force motor_connected and sail_area to 0
 */
class MotorBoat : public Sailboat {
public:
    MotorBoat(const char *frame_str) : Sailboat(frame_str) {
        motor_connected = true;
        sail_area = 0.0;
    }
```
## Speed Architecture
Speed is calculated by solving Newton's Second Law of Motion:

$$ m\\dot u = T-D $$

where m is the mass of the boat, T is the motor thrust and D is the hull drag. 

The steps below show where each term comes from:

### Step 1. Current Speed

[Lines 252-256](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L252-L256)

First the velocity saved at the end of the previous step is converted into the boat's frame (Forward, Sideways, Down). Then only the forward speed is saved.
```cpp
// speed in m/s in body frame
    Vector3f velocity_body = dcm.transposed() * velocity_ef_water;

    // speed along x axis, +ve is forward
    float speed = velocity_body.x;
```
### Step 2. Hull Drag

$$ D= c_D\ u\|u| $$

where  $c_D$ is the stock value drag coefficient, and u is the forward speed previously calculated.

[Lines 267-271](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L267C5-L271C6)

Forward speed is now used to calculate drag for 

```cpp
// hull drag
    float hull_drag = sq(speed) * 0.5f;

    if (!is_positive(speed)) {
        hull_drag *= -1.0f;
    }
```

### Step 3. Thrust

$$ T= F_{Tmax}\\delta_T$$

where $F_{T,max}$ is the motor thrust at full throttle and $δ_T$ is the throttle command from -1 to +1.

[Line 273-285](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L273-L285)
``` cpp
  // throttle force (for motor sailing)
    // gives throttle force == hull drag at 10m/s
    float throttle_force = 0.0f;
    if (motor_connected) {
        if (skid_steering) {
            const float throttle_left = input.servos[MOTORLEFT_SERVO_CH] ? normalise_servo_input(input.servos[MOTORLEFT_SERVO_CH]) : 0;
            const float throttle_right = input.servos[MOTORRIGHT_SERVO_CH] ? normalise_servo_input(input.servos[MOTORRIGHT_SERVO_CH]) : 0;
            throttle_force = (0.5f*(throttle_left + throttle_right)) * 50.0f;
        } else {
            const float throttle_out = input.servos[THROTTLE_SERVO_CH] ? normalise_servo_input(input.servos[THROTTLE_SERVO_CH]) : 0;
            throttle_force = throttle_out * 50.0f;
        }
    }
``` 

[!Note] The stock model treats reverse the same as forward with maximum reverse thrust as -50N. Real boats are usually weaker in reverse.

### Step 4. Acceleration

$$ m\\dot u = T-D $$

In this step the force is built as a three-part vector (forward, sideways and down). The forward part is thrust plus force forward (0 for a motorboat), minus the drag.

The sideways and down parts are 0 since the stock model has no side or vertical forces.

Centripetal acceleration is added to account for the change in direction when the boat is turning.

$$ a_y=ru $$

where $r$ is the yaw rate in rad/s and $u$ is the forward velocity in m/s. Centripetal acceleration acts perpendicular to the forward motion, changing the direction of travel rather than the forward speed.

Finally, acceleration is converted from the boat's frame into the Earth frame (North, East, Down) using the boat's heading. 

This allows the acceleration to be applied in the direction the boat is traveling. The effects of roll and pitch are removed from this transformation.

[Lines 287–300](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L287-L300)

```cpp
    // accel in body frame due acceleration from sail and deceleration from hull friction
    accel_body = Vector3f((throttle_force + force_fwd) - hull_drag, 0, 0);
    accel_body /= mass;

    // add in accel due to direction change
    accel_body.y += radians(yaw_rate) * speed;

    // now in earth frame
    // remove roll and pitch effects from waves
    float r, p, y;
    dcm.to_euler(&r, &p, &y);
    Matrix3f temp_dcm;
    temp_dcm.from_euler(0.0f, 0.0f, y);
    Vector3f accel_earth = temp_dcm * accel_body;
```
### Step 5. Time Step

The simulation calculates how much time has passed between simulation updates. 

This time step, $\Delta t$, determines how long the acceleration calculated in the previous step is applied to the boat.

[Lines 249–250](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L249-L250)

```cpp
    // how much time has passed?
    float delta_time = frame_time_us * 1.0e-6f;
```
### Step 6. New Velocity

The new velocity of the boat is calculated by multiplying the acceleration by the time step and adding the result to the velocity from the previous simulation step. 

For straight-line motion:

$$ u_{k+1}=u_k+\dot{u}_k\Delta t $$

where $u_k$ is the current forward velocity, $u_{k+1}$ is the new forward velocity, $\dot{u}_k$ is the current forward acceleration, and $\Delta t$ is the simulation time step.

Substituting the acceleration equation from Step 4:

$$ u_{k+1}=u_k+\frac{T_k-D_k}{m}\Delta t $$

The new water-relative velocity is stored and used during the next simulation step to calculate the new hull drag and acceleration. This process is repeated throughout the simulation.

The tide velocity is then added to the water-relative velocity to calculate the velocity of the boat relative to the ground. For this analysis, water currents are assumed to be zero.

[Lines 317–319](https://github.com/ArduPilot/ardupilot/blob/Rover-4.7.2/libraries/SITL/SIM_Sailboat.cpp#L317-L319)

```cpp
    // new velocity vector
    velocity_ef_water += accel_earth * delta_time;
    velocity_ef = velocity_ef_water + tide_velocity_ef;
```
## Final Speed Model

Combining the equations from the previous steps, the new forward velocity of the motorboat is calculated using the velocity update equation from Step 6.

$$ u_{k+1}=u_k+\frac{T_k-D_k}{m}\Delta t $$

From Step 2, the hull drag is:

$$ D_k=c_Du_k|u_k| $$

From Step 3, the motor thrust is:

$$ T_k=F_{T,\max}\delta_{T,k} $$

Substituting the thrust and hull drag equations into the velocity update equation gives the final discrete speed model:

$$ \boxed{u_{k+1}=u_k+\frac{F_{T,\max}\delta_{T,k}-c_Du_k|u_k|}{m}\Delta t} $$

| Variable | Description | Units |
|---|---|---|
| $u_{k+1}$ | New forward velocity | m/s |
| $u_k$ | Current forward velocity | m/s |
| $m$ | Mass of the boat | kg |
| $F_{T,\max}$ | Maximum motor thrust | N |
| $c_D$ | Hull drag coefficient | kg/m |
| $\delta_{T,k}$ | Current normalized throttle | Dimensionless |
| $\Delta t$ | Simulation time step | s |

The equation calculates the new forward velocity based on the current velocity, normalized throttle, physical characteristics of the boat, and simulation time step.

The continuous-time representation of the speed model is obtained by integrating the forward acceleration over time:

$$ \boxed{u(t)=u(0)+\frac{1}{m}\int_0^t\left[F_{T,\max}\delta_T(\xi)-c_Du(\xi)|u(\xi)|\right]d\xi} $$

where $u(0)$ is the initial forward velocity of the boat and $\xi$ is the integration variable.

Both representations are nonlinear due to the quadratic hull drag. The discrete representation describes the numerical velocity update used by the stock ArduPilot motorboat under the straight-line motion assumption, while the continuous-time representation provides the basis for analytical modeling and linearization.

All physical parameters are maintained as variables so that the stock motorboat parameters can later be replaced with experimentally determined parameters for the Blackjack USV.

### Stock Motorboat Assumptions and Applicability to the Blackjack USV

- **The boat is traveling in a straight line.**

  This simplifies the speed model by neglecting the effects of turning.

  In a physical USV, rudder deflection and lateral motion can increase hydrodynamic drag and reduce forward velocity.

- **There are no water currents or wave-induced motion.**

  This allows the water-relative and ground-relative velocities to be treated as equal during straight-line motion.

  In a physical USV, water currents and waves can affect the measured velocity, hull resistance, and overall performance of the speed controller.

- **The mass of the boat is constant.**

  The stock motorboat uses a fixed mass. Although the physical mass of the Blackjack can be measured, the effective mass during acceleration may be greater due to the added mass of the surrounding water.

- **Motor thrust is linearly proportional to normalized throttle.**

  This is a significant assumption in the stock motorboat model, as the actual relationship between throttle and thrust in a physical USV may be nonlinear.

  This relationship must be determined experimentally for the Blackjack USV.

- **Motor thrust responds instantaneously to throttle changes.**

  The stock motorboat does not independently model the dynamics of the motor, electronic speed controller (ESC), or propeller.

  In a physical USV, these components introduce delays and transient responses that may affect the overall speed response.

- **Hull drag is proportional to the square of the forward velocity.**

  The stock motorboat uses a constant quadratic drag coefficient.

  In a physical USV, hull resistance may include linear and nonlinear components and may vary with velocity, hull geometry, and operating conditions. 

- **Forward and reverse thrust characteristics are symmetric.**

  The stock motorboat assumes that the motor can produce the same magnitude of thrust in both forward and reverse directions.

  In a physical USV, propeller geometry and propulsion system characteristics may result in different forward and reverse thrust capabilities.

  ## Steady-State Speed

At steady state, the boat is traveling at a constant velocity, meaning that its acceleration is zero.

$$ \dot{u}=0 $$

From Newton's Second Law of Motion:

$$ m\dot{u}=T-D $$

Since the acceleration is zero, the motor thrust must be equal to the hull drag.

$$ T=D $$

Substituting the motor thrust and hull drag equations:

$$ F_{T,\max}\delta_{T,0}=c_Du_0|u_0| $$

Assuming the boat is moving forward ($u_0>0$), the absolute value can be removed.

$$ F_{T,\max}\delta_{T,0}=c_Du_0^2 $$

Solving for the steady-state forward velocity:

$$ \boxed{u_0=\sqrt{\frac{F_{T,\max}\delta_{T,0}}{c_D}}} $$

Alternatively, the normalized throttle required to maintain a given steady-state forward velocity can be calculated as:

$$ \boxed{\delta_{T,0}=\frac{c_Du_0^2}{F_{T,\max}}} $$

| Variable | Description | Units |
|---|---|---|
| $u_0$ | Steady-state forward velocity | m/s |
| $\delta_{T,0}$ | Steady-state normalized throttle | Dimensionless |
| $F_{T,\max}$ | Maximum motor thrust | N |
| $c_D$ | Hull drag coefficient | kg/m |

This relationship shows that the steady-state forward velocity is proportional to the square root of the normalized throttle. Therefore, even though the stock motorboat assumes a linear relationship between throttle and thrust, the relationship between throttle and steady-state velocity is nonlinear due to the quadratic hull drag.

The steady-state velocity and its corresponding normalized throttle establish the equilibrium operating point around which the nonlinear speed model can be linearized.

These assumptions simplify the e stock motorboat dynamics and provide a starting point for the analytical speed model. 

However, replacing the stock parameter values with experimentally determined values may not be sufficient to accurately represent a USV's physical behavior. 

