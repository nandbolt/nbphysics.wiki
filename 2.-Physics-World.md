# Object: oNBP_PhysicsWorld

<img width="500" height="335" alt="physics-world" src="https://github.com/user-attachments/assets/69124f87-833b-4403-b543-c8e81105aa02" />

Holds and processes the physics world. You can generally house a physics world within any object, but this one showcases what should be present to simulate it.

## Instance Variables

### deltaTime

    type: real
    default_value: 1 / 60

The base change in time per physics simulation step. Used along with the simulation speed to calculate dt, the actual delta time passed into function nbpRunPhysics which is called every frame.

### simulationSpeed

    type: real
    default_value: 1

The simulation speed which gets multiplied against deltaTime to calculate dt, the actual delta time passed into function nbpRunPhysics which is called every frame. Larger values => faster simulation, and smaller values greater than 0 => slower simulation.

### rbObject

    type: object_idx
    default_value: oNBP_RigidBody

The rigid body object the world will "check" for and update. With the default value, the physics world will update ALL objects that are or inherit oNBP_RigidBody.

### tObject

    type: object_idx
    default_value: oNBP_Trigger

The trigger object the world will "check" for and update. With the default value, the physics world will update ALL objects that are or inherit oNBP_Trigger.

### maxContacts

    type: int
    default_value: 32

The max amount of contacts that can occur per physics frame. Any more contacts that occur above this will be ignored. Used to initialize the contacts array.

### calculateIterations

    type: bool
    default_value: false

Whether or not the amount of iterations used by the contact resolver is calculated dynamically, or dependent upon the contacts used per frame.

### contactResolver

    type: Struct.ContactResolver
    default_value: new ContactResolver(64)

Holds the contact resolver used by the physics world to resolve contacts.

### contacts

    type: array
    default_value: array (filled with undefined)

Holds the contacts (as structs) that have occurred per physics frame, used by the contact resolver. Does not change in size unless resized manually.

### nextContactIdx

    type: int
    default_value: 0

The cursor used per physics frame for indicating where the contact currently being resolved is in the contacts array.

### maxSpeedyChecks

    type: int
    default_value: 10

The max amount of extra collision checks to do per frame for speedy bodies

# Global functions

These functions are accessible everywhere and generally focused on physics worlds themselves.

## Getters

### nbpGetRigidBodyCount(pw);

    {Id.Instance}   pw    The physics world.

Returns the amount of rigid bodies within the physics simulation.


### nbpGetTriggerCount(pw);

    {Id.Instance}   pw    The physics world.

Returns the amount of triggers within the physics simulation.

## Simulation

### nbpInitNextPhysicsFrame(pw);

    {Id.Instance}   pw    The physics world.

Returns the amount of triggers within the physics simulation.

### nbpRunPhysics(pw, dt);

    {Id.Instance}   pw    The physics world.
    {real}	        dt	  The change in time in the simulation.

Processes all physics within the simulation.

### nbpGenerateContacts(pw);

    {Id.Instance}   pw    The physics world.

Calls all contact generators and reports their contacts, returning the number of contacts.



