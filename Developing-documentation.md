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
// make additional stuff here
skillshot.doFire();
```

- Targetedshot
```
var targetedshot = Targetedshot.create(/*Unit*/ owner, /*Unit*/ target, options /*= {speed: 2000}*/);
// make additional stuff here
targetedshot.doFire();
```

- Basicattack
```
Basicattack.process(this.parent, target, {speed: 2000});
```