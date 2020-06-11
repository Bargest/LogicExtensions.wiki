Welcome to the LogicExtensions wiki!

# API description

## General Purpose APIs

### print
    Syntax:
        print(msg)
    Prints message to console. 
    Parameters:  
        msg - object to print

### typeof
    Syntax:
        typeof(obj)
    Get object type
    Parameters:
        obj - object to get type
    Returns:
        type string

### int
    Syntax:
        int(value)
    Convert to integer
    Parameters:
        value - value to convert
    Returns:
        int value

### float
    Syntax:
        float(value)
    Convert to floating point number
    Parameters:
        value - value to convert
    Returns:
        floating point value

### str
    Syntax:
        str(value)
    Convert to string
    Parameters:
        value - value to convert
    Returns:
        string

### cli
    Syntax:
        cli()
    Clear interrupts

### sti
    Syntax:
        sti()
    Set interrupts

### asleep
    Syntax:
        asleep()
    Pause execution until next frame

### irqv
    Syntax:
        irqv(pio, handler, threshold, mode)
    Set IRQ vector
    Parameters:
        pio - PIO id
        handler - irq callback as function (id, treshold, front)
        threshold - (default=0) floating-point value, pio threshold in the range of [0..1)
        mode - (default=0) 0 - trigger on each front, 1 - uprising, 2 - downfalling 

### irq
    Syntax:
        irq(int pio)
    Trigger IRQ vector
    Parameters:
        pio - PIO id (= irq id)
    
### readSensor
    Syntax:
        readSensor(pio)
    Read sensor (emulator) measures
    Parameters:
        pio - PIO id, that sensor, speedometer, anglometer, or altimeter is emulating
    Returns:
        Dictionary containing information that the block reads.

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

### in
    Syntax:
        in(pio)
    Read value from PIO.
    Parameters:
        pio - PIO id
    Returns:
        PIO input value in range of [0..1]
    
### out
    Syntax:
        out(pio, value)
    Write value to PIO.
    Parameters:
        pio - PIO id
        value - value in range of [0..1] to write
    
### setTimeout
    Syntax:
        setTimeout(timeout, callback)
    Set callback that will be executed after timeout
    Parameters:
        timeout: float - seconds until triggering timeout
        callback: func - function that will be executed
    Returns:
        timeout id

### clearTimeout
    Syntax:
        clearTimeout(timeoutId)
    Cancel timeout, set by setTimeout
    Parameters:
        timeoutId: int - timeout id, returned by setTimeout

## Math APIs

The following functions are just wrappers of the corresponding C# functions. You can refer to the C# documentation for handling of edge cases.

### Math.sin
    Syntax:
        Math.sin(a)
    Parameters:
        a - angle in radians
    Returns:
        sin

### Math.cos
    Syntax:
        Math.cos(a)
    Parameters:
        a - angle in radians
    Returns:
        cos

### Math.tan
    Syntax:
        Math.tan(a)
    Parameters:
        a - angle in radians
    Returns:
        tan

### Math.asin
    Syntax:
        Math.asin(a)
    Parameters:
        a - sin
    Returns:
        angle in radians

### Math.acos
    Syntax:
        Math.acos(a)
    Parameters:
        a - cos
    Returns:
        angle in radians

### Math.atan
    Syntax:
        Math.atan(a)
    Parameters:
        a - tan
    Returns:
        angle in radians

### Math.pow
    Syntax:
        Math.pow(x, y)
    Calculate power x ^ y.
    Parameters:
        x - value
        y - power
    Returns:
        pow

### Math.log
    Syntax:
        Math.log(value, newBase)
    Get logarifm.
    Parameters:
        value - value to apply logarifm
        newBase - logarifm base
    Returns:
        log

### Math.sqrt
    Syntax:
        Math.sqrt(value)
    Get square root.
    Parameters:
        value - value to apply square root
    Returns:
        square root of value

### Math.abs
    Syntax:
        Math.abs(value)
    Get absolute value (change sign if negative).
    Parameters:
        value - value to get absolute
    Returns:
        absolute value

## Object APIs

### Object.keys
    Syntax:
        Object.keys(object)
    Gets all keys for object.
    Parameters:
        object - object to get keys
    Returns:
        array of object keys
