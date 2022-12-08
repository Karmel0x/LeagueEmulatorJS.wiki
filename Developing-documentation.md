@experimental

## Picking unit objects

- get units filtered by team and type  
`global.getUnits(team = 'ALL', type = 'ALL')`

- get unit by netId  
`global.unitsNetId[netId]`


## Missiles/attacks

- Skillshot (extends Missile)
```
var skillshot = Skillshot.create(/*Unit*/ owner, /*Vector2*/ TargetPosition, options = {
    speed: 2000, range: 25000, radius: 160
});

//Skillshot (Missile) {
//    netId: (nextNetId),
//    parent: /*Unit*/ (owner),
//    target: /*Dummytarget*/ {Position: Vector2},
//    callbacks: {move: {}, collision: {}}.
//}

// make additional stuff here
//owner.spawnProjectileAns(CastInfo, this.PackageHash);

skillshot.reachedDest = (target) => {
	// returning missile (lux w)
	var targetedshot = Targetedshot.create(owner, owner, options);
	targetedshot.Position = skillshot.Position.clone();
	//owner.spawnProjectileAns(CastInfo, this.PackageHash);
	targetedshot.doFire();
};

skillshot.doFire();
```

- example Movement collision callback (may apply to Missile and Unit)
```
var collidedWith = [];
skillshot.callbacks.collision._ = {
	options: {
		range: skillshot.options.radius,
	},
	function: (target) => {
		// we don't want to hit self
		// we don't want to hit other units multiple times
		// we don't want to hit ally units
		if(skillshot.parent == target || collidedWith.includes(target) || skillshot.parent.info.team == target.info.team)
			return;
		
		collidedWith.push(target);
		
		// unit.battle is current health stats
		skillshot.parent.battle.attack(target);

		// check if target is moveable
		if(target.Movement?.knockUp)
			target.Movement.knockUp({
				// todo: function to calculate knock values
				duration: 0.75,
				ParabolicGravity: 16.5,
				Facing: 1,
			});
	},
};
```

- Targetedshot (extends Missile)
```
var targetedshot = Targetedshot.create(/*Unit*/ owner, /*Unit*/ target, options /*= {speed: 2000}*/);
// make additional stuff here
targetedshot.doFire();
```

- Basicattack
```
Basicattack.process(this.parent, target, {speed: 2000});
```