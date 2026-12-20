# Autosaved RL pendulum responses

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)

## Reflective check-ins

### action_demo_takeaway

Staying still is impossible without 0

+/- 3 was the best I tried. +4 and -3 were equal at 180 steps.

### algorithm_policy_map_texture

Q table has more rigid rules, but both show a right bias

### algorithm_table_size

**Choice:** It has 8 times as many rows

### background_design_parts

The agent observes the pole's angle, can push the cart to the right, and receives a higher reward for keeping the pole upright and balanced.

### ethical_observation_vs_reward

It won't learn to avoid it because it can optimize some paths by doing it with no consequence.

### evaluation_replay_curve_DQN_170

The bot balanced for 210 steps in the replay, better than the roughly 130 steps it averaged toward the end of training.

### evaluation_replay_curve_Q-learning_120

My best run out of the last 10 training episodes was 72 steps, but in the replay it made it 166 steps before hitting the animal.

### evaluation_replay_curve_Q-learning_380

Yes, and a few of my runs were close to 300.

### observation_demo_takeaway

Step 2, with less information, balanced the longest. Perhaps extra data trains the model on pole angle too much

### pendulum_state_variables

### policy_map_reading_DQN_170

At a pole angle of around 5 degrees and an angular velocity of 1, the agent preferred a force of +10.

### policy_map_reading_Q-learning_120

With the cart stopped at 0 and the pole at 5 degrees, it preferred no push at an angular velocity of 0.5 and a push of +10 at 1.5.

### policy_map_reading_Q-learning_380

At a pole angle of around 5 degrees and an angular velocity of -0.5, the agent preferred a force of -10. Interestingly, it preferred -10 regardless of the pole's angle or angular velocity

### reward_abs_angle

pole angle can be negative, and neg times neg is positive.

### reward_demo_objective

Differing reward algorithms.

## Mission explanations

### mission_1

**Reward:** I thought giving it a point for every step the pole stayed up made sense since the goal was to keep it balanced as long as possible. I tried other versions using abs of pole angle and cosine but they didn't worl. More complex rewards in the demo failed.

**Observation:** I wanted it to know which way the pole was leaning, how fast it was tipping, and whether the cart was already moving that way. I started with more but educed it

**Action:** All actions so it has flexibility

**Policy Map:** With the cart stopped in the center, it preferred -10 across the whole map, but the higher values near zero angular velocity tell me it expected to balance longer when the pole was barely rotating.

### mission_2

**Reward:** I kept the same reward function from Mission 1 since it worked.

**Observation:** I replaced cart velocity with cart position since keeping the cart centered/low variation was important

**Action:** Mission 1 was successful.

**Policy Map:** I think the bot learned to switch between all three actions based on the pole's angle and angular velocity better than mission 1.

### mission_3

**Reward:** I kept the point per step, added 0.1 times the signed distance to the animal, and took off 100 points if either the cart or the pole hit it since I wanted it to balance without hitting the animal.

**Observation:** I kept the pole angle and angular velocity to help it balance and used the cart position and distance to the animal so it could tell where it was in relation to the animal.

**Action:** Holdover from Mission 1 and 2 success

**Policy Map:** I noticed it switched from coasting to pushing right as the pole tipped right faster, but the highest values were when the pole was slowly rotating left.

## Final reflection

I really enjoyed it as a last lab. It would be cool to see what we we trained on a physical cart and pendulum and the difficulty of porting sim to real life. I would love to try a two-link pendulum and other rewards. 

It was also interesting that I passed mission three even though I eventually hit the animal. It would be cool to add another layer to the test to see how often and at what step the animal is hit. It could also be cool to add in some of the stuff from the last lab and lidar or other information in some way.
