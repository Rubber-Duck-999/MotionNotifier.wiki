# Welcome to the HouseGuard-CameraMonitor wiki!

This will be written in C++

## Behaviour
CM - By far the most processing and rules based component, saves image or video if motion in view is detected. Alerts other components if motion is detected.

## Camera Monitor Requirements
1. If motion as represented by moving shapes (rules for motion to be decided upon later) is detected for longer than 2 seconds, the component must publish a Motion Response topic with a timestamp based on accurate the shape is to a live object.
1. The component must only record motion in 2 hour spans locally and hold up to 2 time windows of data until motion has been agreed to not have occurred in each of the windows. Design below: 
   * Window 1, Time: 12:00 Record till 14:00
   * Window 2, Time: 14:00 Record till 16:00
   * At this point remove Window 1 if motion was not recorded at least once in this time block.
   * Window 3, Time 16:00 Record till 18:00
1. If motion does occur images must be taken immediately and be accesible by DBM for callback if required 
1. If camera is unresponsive for up to 5 seconds, publish a Failure topic with possible error.

## CM Interface

| Subscribe Topics | Publish Topics     |
| ---------        |:------------------:|
|                  | Failure (Camera)   |
|                  | Event CM           |
|                  | Motion Response    |

## Events

* Images hit limit
