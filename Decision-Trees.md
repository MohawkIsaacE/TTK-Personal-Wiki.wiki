# State Charts

## Sniper Stationary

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

## Rifle Ranger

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

## Pistol Pursuer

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
    end
  Unique-->Dying
  end
```

## Melee Monster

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

## Shotgun Surpriser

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

## Shotgun Sprinter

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

