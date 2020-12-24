# Welcome to the HouseGuard-CameraMonitor wiki!

This will be written in Python

## Behaviour
CM - By far the most processing and rules based component, saves image or video if motion in view is detected. Alerts other components if motion is detected.

## Camera Monitor Requirements
1. If motion as represented by moving shapes (rules for motion to be decided upon later) is detected for longer than 2 seconds, the component must publish a Motion Response topic with a timestamp based on accurate the shape is to a live object.
1. If motion does occur images must be taken immediately and Motion Response published with the filename and time and accuracy.
1. If camera is unresponsive for up to 5 seconds, publish a Failure topic with possible error.

## CM Interface

| Subscribe Topics | Publish Topics     |
| ---------        |:------------------:|
| Component Stop   | Failure (Camera)   |
|                  | Event CM           |
|                  | Motion Response    |

## Events

* Images hit limit
