The [COLLIDER_ADVANCED](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#collider_advanced) MASComponent feature allows for the emulation of touch-enabled props.

The basic [COLLIDER_EVENT](https://github.com/MOARdV/AvionicsSystems/wiki/MASComponent#collider_event) reports click and release actions, and it can report mouse drag activity, it can not provide information on where within the collider the mouse clicked, or where within collider the mouse was dragged while the button was held.

The Advanced Collider is aware of where within the Unity BoxCollider the "collision" happened when the mouse was clicked, and it knows where within the bounds the mouse was moved while it was held.  Because there's more information available, configuring a prop to use an advanced collider is a little more involved than configuring a prop for the basic Collider Event.
