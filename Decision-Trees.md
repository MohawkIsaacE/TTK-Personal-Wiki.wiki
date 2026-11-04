Sniper Stationary State Chart
```mermaid
---
config:
  theme: redux-dark-color
---
graph TD;
  subgraph States
  direction LR;
    subgraph Unique
     direction TD;
      Idle-->Alert;
      Alert-->Idle & Aiming;
      Aiming-->Alert & Shooting;
      Shooting-->Recovering;
      Recovering-->Aiming;
    end
  Unique-->Dying
  end
```