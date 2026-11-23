# State Charts

## Common Elements

Each enemy must have the same basic states to function.
- Idle State: When the enemy is waiting for something to do
- Alert State: After the enemy has seen the player, but they player is either gone or the enemy is transitioning to another state that requires being alert
- Dying State: Each enemy must be able to die, and this state should override every other state. We will check the enemy's health before deciding to continue with a state.

## Sniper Stationary

The goal of the sniper is to deter the player from playing too far back and slow. We want to remind the player to progress quickly, as time is their most valuable resource. To do this, we have the sniper's aggro range be very long. The sniper has a short aim time with a line pointing towards the player so that they can see they're being targeted. When the sniper is ready to shoot, the aim stops following the player so they have a change to dodge the shot. If the player stands still, or doesn't move in time, they will get hit.

In the sniper state chart, we can see that there is a basic loop of Aiming at the player, Shooting, then Recovering (recoil).

```mermaid
---
config:
  theme: redux-dark-color
---
graph TD;
  subgraph States
  direction TD;
    subgraph Unique
     direction LR;
      Idle-->Alert;
      Alert-->Idle & Aiming;
      Aiming-->Alert & Shooting;
      Shooting-->Recovering;
      Recovering-->Aiming;
    end
  Unique-->Dying
  end
```

### Pistol Pursuer

The goal of the pursuer enemy is to deter the player from standing around during a level. After another enemy sees the player or is defeated, they will send out an alert (UnityEvent) with the player's location. Then, the pursuer will start running toward that position to take out the player. 

```mermaid
---
config:
  theme: redux-dark-color
---
graph TD;
  subgraph States
  direction TD;
    subgraph Unique
     direction LR;
      Idle-->Alert & Communicating;
      Communicating-->Chasing;
      Alert-->Idle & Chasing;
      Searching-->Chasing & Alert;
      Chasing-->Shooting & Searching;
      Shooting-->Searching;
    end
  Unique-->Dying
  end
```

### Shotgun Surpriser

The goal of the surpriser enemy is to deter the player from entering rooms absent-mindedly. Although the game is fast-paced, the play should still be cautious of dangers in each room. This means the puzzles, general level design, and enemies lurking behind walls.

```mermaid
---
config:
  theme: redux-dark-color
---
graph TD;
  subgraph States
  direction TD;
    subgraph Unique
     direction LR;
      Idle-->Alert;
      Alert-->Idle & Surprise;
      Surprise-->Shooting;
      Shooting-->Recovering;
      Recovering-->Alert;
    end
  Unique-->Dying
  end
```

## Unused

Each enemy in the unused section is a remnant of communication failure. At the start of the project, I wanted to create multiple enemies that could interact with each other and play test different versions. As the team discussed more about the game, I realised that I hadn't talked to the level designers about what they wanted the enemies to do in their levels. After discussing the enemies with them, we decided to shelve the following enemies, as they do not currently fit into the levels that have been made. Part of the design and implementation process is deciding not to use something. Although, this does not mean that we deleted the enemies altogether. Their code can be reused for other purposes, and they can still be implemented later into the game if designers end up wanting to use them.

### Shotgun Sprinter

```mermaid
---
config:
  theme: redux-dark-color
---
graph TD;
  subgraph States
  direction TD;
    subgraph Unique
     direction LR;
      Idle-->Alert;
      Alert-->Idle & Sprinting;
      Sprinting-->Recovery;
      Recovery-->Alert;
    end
  Unique-->Dying
  end
```

### Rifle Ranger

```mermaid
---
config:
  theme: redux-dark-color
---
graph TD;
  subgraph States
  direction TD;
    subgraph Unique
     direction LR;
      Idle-->Alert & Patrolling;
      Alert-->Idle & Shooting;
      Patrolling-->Idle & Alert;
      Shooting-->Alert;
    end
  Unique-->Dying
  end
```
### Melee Monster

```mermaid
---
config:
  theme: redux-dark-color
---
graph LR;
  subgraph States
  direction LR;

    subgraph Unique
    direction LR;
      Idle-->Alert & Wander;
      Wander-->Alert & Idle;
      Alert-->Idle & Biting;
      Biting-->Alert;
    end

    subgraph Recovery
    direction LR;
      Fleeing-->Healing;
      Healing-->Fleeing & Idle;
    end
    
  Unique-->Fleeing;
  Recovery-->Dying;
  Unique-->Dying;
  end
```