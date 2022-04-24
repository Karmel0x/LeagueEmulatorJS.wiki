## Picking unit objects

- get units filtered by team and type  
`global.getUnits(team = 'ALL', type = 'ALL')`

- get unit by netId  
`global.unitsNetId[netId]`


## Missiles/attacks

- Skillshot
```
var skillshot = Skillshot.create(/*Unit*/ owner, /*Vector2*/ TargetPosition, options = {
    speed: 2000, range: 25000, radius: 160
});
skillshot.missile.firefire(skillshot.target);
```

- Targetedshot
```
var targetedshot = Targetedshot.create(/*Unit*/ owner, /*Unit*/ target, options /*= {speed: 2000}*/);
targetedshot.missile.fire();
```

- Basicattack
```
Basicattack.fire(this.parent, target, {speed: 2000});
```