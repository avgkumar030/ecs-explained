# ecs-explained-tennis_ball_bouncing

Explain the working on an Entity Component System. 

- Entity (Container) - that hooks everything together
- Component (The data) - traits of the object hooked to the Entity
- System (Brains behind the operation / LOGIC) - defines the behavior

In this example, we open the camera on the iPhone and let the user pick up a tennis ball and let it bounce.
1. Entity - a container for the tennis ball
2. Component - defines the properties of the tennis ball like, color, appearance, weight etc.
3. System - handles the bouncing logic and the lighting based on the life of the ball
