### movement.h

`void moveForward(int forwardPin, int backwardPin)` - Powers forward linear actuator to extend

`void moveBackward(int backwardPin, int forwardPin` - Powers forward linear actuator to contract

`void moveLeft(int leftPin, int rightPin)` - Powers motor to move arm left

`void moveRight(int rightPin, int leftPin)` - Powers motor to move arm right

`void moveUp(int upPin, int downPin)` - Powers upward linear actuator to extend

`void moveDown(int downPin, int upPin)` - Powers upward linear actuator to contract

### ultrasonic.h

`int readDistance(int trigPin, int echoPin)` - Returns distance from ultrasonic sensor to object