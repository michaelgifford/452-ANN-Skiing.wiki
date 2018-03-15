452-ANN-Skiing wiki



(Some info about Gym/Atari/Skiing-v0)______________________

Input dimensionality:
Raw Atari frames are 210 × 160 pixel images with a 128 color palette
(Although Skiing-v0 seems to have 250x160)
-> can crop/reduce dim/reduce to black & white to make computation less demanding
E.g.: 
    Input_dim=  84x84x4 (4, because network gets last 4 frames)

* time Step limit: 1000 (have to solve game before, or is reset)
* Trials: 100
* Reward threshold: None
* Reward range: +-infinity

Observations: 
    - RGB image of screen
    - array of shape Box(250,160,3)
    - return info with env.observation_space

Actions:
    - action repeatedly performed for duration of k frames
    - k uniformly sampled from 2,3,4 (1 action per 2-4 frames)
    - return info with env.action_space 
    - Discrete(3) -> valid actions 0,1,2
