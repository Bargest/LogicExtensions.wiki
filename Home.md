Welcome to the LogicExtensions wiki!

# API description

## General Purpose APIs

### print: print message to console
    msg: object - message to print

### typeof: get object type
    obj: object - object to get type

### int: convert to integer
    value: object - value to convert

### float: convert to floating point number
    value: object - value to convert

### str: convert to string
    value: object - value to convert

### cli: clear interrupts

### sti: set interrupts

### asleep: pause execution until next frame

### irqv: set IRQ vector
    pio: int - PIO id
    handler: func - irq callback as function (id, treshold, front)
    threshold: float - (default=0) pio threshold in the range of [0..1)
    mode: int - (default=0) 0 - trigger on each front, 1 - uprising, 2 - downfalling 

### irq: trigger IRQ vector
    pio: int - PIO id (= irq id)
    
### readSensor: read sensor (emulator) measures
    pio: int - PIO id, that sensor, speedometer, anglometer, or altimeter is emulating
    The return value will be a dictionary containing information that the block reads. 
The function will return null unless the PIO being emulated has a non-zero value. So for example in anglometer you should set the minimal height to something negative and the maximum height to a huge value to make sure the output is always valid. All the axes are the axes of the game, not of the moving blocks.
* When input is PIO id  of a sensor, the return value contains fields
    * static: 1 when the object detected is static and 0 otherwise
    * type: type string of object. Possible object types are:
        * bomb
        * block
        * projectile
        * dead
        * unit
        * creature (fallback from unit, possibly you'll never see it)
        * breakable
        * entity
        * other
    * relativePos: a dict containing fields x, y, z for relative position of object detected
    * absolutePos: a dict containing fields x, y, z for absolute position of object detected
    * velocity: a dict containing fields x, y, z for velocity of object detected
* When input is PIO id  of a speedometer, the return value contains field
    * velocity: a dict containing fields x, y, z for velocity of speedometer
* When input is PIO id  of a altimeter, the return value contains field
    * absolutePos: a dict containing fields x, y, z for absolute position of altimeter
* When input is PIO id  of a anglometer, the return value contains fields
    * quaternion: a dict containing fields w, x, y, z for quaternion representing the rotation of the block
    * velocity: a dict containing fields x, y, z for angular velocity of block

### in: read value from PIO
    pio: int - PIO id
    
### out: write value to PIO
    pio: int - PIO id
    value: float - value [0..1] to write
    
### setTimeout: set callback that will be executed after timeout
    timeout: float - seconds until triggering timeout
    callback: func - function that will be executed
    
### clearTimeout: cancel timeout, set by setTimeout
    timeoutId: int - timeout id, returned by setTimeout

## Math APIs

The following functions are just wrappers of the corresponding C# functions. You can refer to the C# documentation for handling of edge cases.

### Math.sin
    a: angle in radians

### Math.cos
    a: angle in radians

### Math.tan
    a: angle in radians

### Math.asin

### Math.acos

### Math.atan

### Math.pow

### Math.log

### Math.sqrt

### Math.abs
