# Welcome to the HouseGuard-MVNParent wiki!

This will be written in Golang & Python

## Behaviour
CM - By far the most processing and rules based component, saves image or video if motion in view is detected. Alerts other components if motion is detected.

## Database Manager Requirements
1. If motion as represented by moving shapes (rules for motion to be decided upon later) is detected for longer than 1 second, the component must publish a Motion Response topic with a timestamp.
1. The component must only record motion in 2 hour spans and hold up to 2 time windows of data until motion has been agreed to not have occurred in each of the windows. Design below: 
   * Window 1, Time: 12:00 Record till 14:00
   * Window 2, Time: 14:00 Record till 16:00
   * At this point remove Window 1 if motion was not recorded at least once in this time block.
   * Window 3, Time 16:00 Record till 18:00
1. If camera is unresponsive for up to 10 seconds, publish a Failure topic with possible error.

## CM Interface

| Subscribe Topics | Publish Topics     |
| ---------        |:------------------:|
|                  | Failure (Camera)   |
|                  | Event CM           |
|                  | Motion Response    |


