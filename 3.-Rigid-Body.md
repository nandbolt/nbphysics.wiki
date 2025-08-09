# Object: oNBP_RigidBody

<img width="236" height="150" alt="rigid-body" src="https://github.com/user-attachments/assets/afacfad2-5877-4149-bbcc-9938dc54824c" />

These are the bodies that move about in the simulation and can be influenced by force and contact generators.

## Body Property Instance Variables

### inverseMass

    type: real
    default_value: 1

Used in acceleration calculations, acceleration = force * inverse mass (inverseMass = 0 => infinite mass, doesn't move in collisions). The higher the inverse mass, the 'lighter' the body.

### shape

    type: Enum.NBPShape
    default_value: NBPShape.RECT

What shape the body is represented as (rectangle, rotated rectangle, circle). Shape should be changed using nbpSetShape(rb, shape). Default is normal rectangle.

### bounciness

    type: real
    default_value: 1

How bouncy the object is during collisions (0 = no bounce, 1 = max bounce). Bounce is averaged between the two bodies during collisions.

### orientation

    type: Struct.Matrix22
    default_value: new Matrix(-image_angle)

A rotation matrix representing the body's orientation in computer coordinates (+y is down, +x is right). When changing the angle of the rigid body, use nbpSetAngle(rb, angle) to automatically update the matrix.

### motion

    type: real
    default_value: 0

Holds the motion of the body, used for putting the body to sleep or not.

### isAwake

    type: bool
    default_value: true

Rigid bodies can be put to sleep to avoid integration/collision functions.

### canSleep

    type: bool
    default_value: true

Used to prevent specific bodies from being put to sleep, such as the player.

### speedy

    type: bool
    default_value: false

Will check collisions based on distance traveled rather than speed, making high
speed bodies less likely to pass through walls.

### speedOverflow

    type: real
    default_value: 0

Only used if speedy: the amount of speed over the limit. The limit is based off of the body's radius, and is recalculated every frame.

## Environmental Property Instance Variables

### grav

    type: Struct.Vector2
    default_value: new Vector2()

Applies a constant force (or gravity) to the body.

### damping

    type: real
    default_value: 0.995

Applies general friction, slowing down bodies (0 = max friction, 1 = no friction).

### bitmask

    type: int
    default_value: 1

Used for collision checks, this is the layer where the body 'lives'. There are 8 potential layers, or bits and can be set using nbpSetBitmask(rb, bits). Collisions will only occur between bodies having at least one similar bit, or layer, with each other. The default mask is 1 => 10000000.

### bitmaskString

    type: string
    default_value: "10000000"

Updates everytime the bitmask is changed. Used for reference.

### collisionBitmask

    type: int
    default_value: 1

Used for collision checks, this is the layer the body 'checks' for collisions. There are 8 potential layers, or bits and can be set using nbpSetBitmask(rb, bits). Collisions will only occur between bodies having at least one similar bit, or layer, with each other. The default mask is 1 => 10000000.

### collisionBitmaskString

    type: string
    default_value: "10000000"

Updates everytime the collision bitmask is changed. Used for reference.

### normals

    type: array
    default_value: []

Holds all contact normals currently generated this frame.

### bodies

    type: array
    default_value: []

Holds all bodies contacted this frame.

## Movement Vector Instance Variables

### velocity

    type: Struct.Vector2
    default_value: new Vector2()

Updates the position every frame, velocity = Δdistance / Δtime.

### acceleration

    type: Struct.Vector2
    default_value: new Vector2()

Updates the velocity every frame, acceleration = Δvelocity / Δtime.

### force

    type: Struct.Vector2
    default_value: new Vector2()

Used to calculate acclerations every frame, force = mass * acceleration, net force = sum of all forces.

### prevForce

    type: Struct.Vector2
    default_value: new Vector2()

Stores the previous force, used for bookkeeping since the force is cleared every frame.

## Physics Generator Instance Variables

### forceGens

    type: array
    default_value: []

Holds registered force generators that will be applied to the body by a physics world. To add a force generator, use nbpAddForceGen(rb, fg).

### contactGens

    type: array
    default_value: []

Holds registered contact generators that will be applied to the body by a physics world. To add a contact generator, use nbpAddContactGen(rb, cg).

### triggerGens

    type: array
    default_value: []

Holds registered trigger generators that will activate once in contact. To add a trigger generator, use nbpAddTriggerGen(rb, tg).

## Trigger Instance Variables

### triggers

    type: array
    default_value: []

Holds the triggers currently being triggered. Used to detect onTriggerExit(trigger).

## Debug Instance Variables

### color

    type: color
    default_value: #ffff55

The color of body when drawn (default color for rect is yellow)

### outlines

    type: bool
    default_value: true

If true, shows all of the possible shape's outlines (circle, rotated rect, rect)

### funcDrawShape

    type: function
    default_value: nbpDrawRect

The function used to draw the shape.

# Instance functions

## Triggers

### onTriggerEnter(trigger);

    {Id.Instance}   trigger    The trigger entering.

Called once when the body enters the trigger.

### onTriggerExit(trigger);

    {Id.Instance}   trigger    The trigger exiting.

Called once when the body exits the trigger.

# Global functions

These functions are accessible everywhere and generally focused on rigid bodies themselves.

## Getters/Setters

### nbpGetMass(???);

    {???}   ???    ???.

???


### nbpSetMass(???);

    {???}   ???    ???.

???


### nbpGetWidth(???);

    {???}   ???    ???.

???


### nbpGetHeight(???);

    {???}   ???    ???.

???


### nbpGetRadius(???);

    {???}   ???    ???.

???


### nbpSetAngle(???);

    {???}   ???    ???.

???


### nbpSetShape(???);

    {???}   ???    ???.

???


### nbpSetLayers(???);

    {???}   ???    ???.

???


### nbpSetAwake(???);

    {???}   ???    ???.

???

## Properties

### nbpHasFiniteMass(???);

    {???}   ???    ???.

???

### nbpHasLayerCollision(???);

    {???}   ???    ???.

???

## Simulation


### nbpClearForces(???);

    {???}   ???    ???.

???

### nbpAddForce(???);

    {???}   ???    ???.

???

### nbpAddForceVector(???);

    {???}   ???    ???.

???

### nbpAddForceGen(???);

    {???}   ???    ???.

???

### nbpRemoveForceGen(???);

    {???}   ???    ???.

???

### nbpClearForceGens(???);

    {???}   ???    ???.

???

### nbpApplyForceGens(???);

    {???}   ???    ???.

???

### nbpAddContactGen(???);

    {???}   ???    ???.

???

### nbpRemoveContactGen(???);

    {???}   ???    ???.

???

### nbpClearContactGens(???);

    {???}   ???    ???.

???

### nbpAddTriggerGen(???);

    {???}   ???    ???.

???

### nbpRemoveTriggerGen(???);

    {???}   ???    ???.

???

### nbpClearTriggerGens(???);

    {???}   ???    ???.

???

### nbpAddTrigger(???);

    {???}   ???    ???.

???

### nbpRemoveTrigger(???);

    {???}   ???    ???.

???

### nbpHasTrigger(???);

    {???}   ???    ???.

???

### nbpClearTriggers(???);

    {???}   ???    ???.

???

### nbpUpdateTriggerGens(???);

    {???}   ???    ???.

???

### nbpIntegrate(???);

    {???}   ???    ???.

???

## Debug

### nbpDrawRect(???);

    {???}   ???    ???.

???

### nbpDrawRotatedRect(???);

    {???}   ???    ???.

???

### nbpDrawCircle(???);

    {???}   ???    ???.

???