Welcome to the LogicExtensions wiki!

# API description
## print: print message to console
    msg: object - message to print

## typeof: get object type
    obj: object - object to get type

## int: convert to integer
    value: object - value to convert

## float: convert to floating point number
    value: object - value to convert

## str: convert to string
    value: object - value to convert

## cli: clear interrupts

## sti: set interrupts

## asleep: pause execution until next frame

## irqv: set IRQ vector
    pio: int - PIO id
    handler: func - irq callback as function (id, treshold, front)
    threshold: float - (default=0) pio threshold in the range of [0..1)
    mode: int - (default=0) 0 - trigger on each front, 1 - uprising, 2 - downfalling 

## irq: trigger IRQ vector
    pio: int - PIO id (= irq id)
    
## readSensor: read sensor (emulator) measuers
    pio: int - PIO id, that sensor is emulating
    
## in: read value from PIO
    pio: int - PIO id
    
## out: write value to PIO
    pio: int - PIO id
    value: float - value [0..1] to write
    
## setTimeout: set callback that will be executed after timeout
    timeout: float - seconds until triggering timeout
    callback: func - function that will be executed
    
## clearTimeout: cancel timeout, set by setTimeout
    timeoutId: int - timeout id, returned by setTimeout
    