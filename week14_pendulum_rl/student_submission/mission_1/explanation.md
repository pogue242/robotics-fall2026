# Mission 1 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: Q-learning
- Observations: pole_angular_velocity, cart_velocity, pole_angle
- Actions: -10, 0, 10
- Reward function: 1 x alive each step
- Steps balanced: 300
- Mean cart offset: 2.1% of half-track

## Explanations

### Reward

I thought giving it a point for every step the pole stayed up made sense since the goal was to keep it balanced as long as possible. I tried other versions using abs of pole angle and cosine but they didn't worl. More complex rewards in the demo failed.

### Observation

I wanted it to know which way the pole was leaning, how fast it was tipping, and whether the cart was already moving that way. I started with more but educed it

### Action

All actions so it has flexibility

### Policy_Map

With the cart stopped in the center, it preferred -10 across the whole map, but the higher values near zero angular velocity tell me it expected to balance longer when the pole was barely rotating.