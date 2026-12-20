# Mission 3 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: Q-learning
- Observations: animal_distance, pole_angle, pole_angular_velocity, cart_position
- Actions: -10, 0, 10
- Reward function: 1 x alive each step + -100 x pole hit animal + 0.1 x distance to animal + -100 x cart hit animal
- Steps balanced: 166
- Mean cart offset: 35.1% of half-track

## Explanations

### Reward

I kept the point per step, added 0.1 times the signed distance to the animal, and took off 100 points if either the cart or the pole hit it since I wanted it to balance without hitting the animal.

### Observation

I kept the pole angle and angular velocity to help it balance and used the cart position and distance to the animal so it could tell where it was in relation to the animal.

### Action

Holdover from Mission 1 and 2 success

### Policy_Map

I noticed it switched from coasting to pushing right as the pole tipped right faster, but the highest values were when the pole was slowly rotating left.