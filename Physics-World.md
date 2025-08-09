# Object

### oNBP_PhysicsWorld

Holds and processes the physics world. You can generally house a physics world within any object, but this one showcases what should be present to simulate it.

# Global functions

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



