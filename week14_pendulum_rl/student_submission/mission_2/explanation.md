# Mission 2 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: DQN
- Observations: cart_position, pole_angle, pole_angular_velocity
- Actions: -10, 0, 10
- Reward function: 1 x alive each step
- Steps balanced: 210
- Mean cart offset: 20.3% of half-track

## Explanations

### Reward

I kept the same reward function from Mission 1 since it worked.

### Observation

I replaced cart velocity with cart position since keeping the cart centered/low variation was important

### Action

Mission 1 was successful.

### Policy_Map

I think the bot learned to switch between all three actions based on the pole's angle and angular velocity better than mission 1.