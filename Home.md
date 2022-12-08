
## directories
- [Core](../tree/master/Core) - core functions containing most basic functions which are necessary for project like networking etc.


- [Functions](../tree/master/Functions) - additional functions which are necessary for project but doesn't fits to core, rather used for logic
	- [Functions/PositionHelper](../tree/master/Functions/PositionHelper) - position related functions, mainly to calculate range
		- [CENTER_TO_CENTER](../tree/master/Functions/PositionHelper/CENTER_TO_CENTER.js) (base) used for targeted skills
		- [CENTER_TO_EDGE](../tree/master/Functions/PositionHelper/CENTER_TO_EDGE.js) used for skill shots
		- [EDGE_TO_CENTER](../tree/master/Functions/PositionHelper/EDGE_TO_CENTER.js)
		- [EDGE_TO_EDGE](../tree/master/Functions/PositionHelper/EDGE_TO_EDGE.js) used for basic attacks


- [Game](../tree/master/Game) - functions which are necessary for specific game type (moba)
	- [Game/Components](../tree/master/Game/Components) - here we have things like:
		- [MovementSimulation](../tree/master/Game/Components/MovementSimulation.js) which is used to handle move on server side
		- [Pathfinding](../tree/master/Game/Components/Pathfinding.js) used to find path avoiding obstacles
		- [Spawn](../tree/master/Game/Components/Spawn.js) used to handle ~~minion~~ spawn times
	- [Game/DataMethods](../tree/master/Game/DataMethods) - here we have abstract classes which must be used in `Game/LeagueData`
	- [Game/LeagueData](../tree/master/Game/LeagueData) - here we have specific game things (league)
		- [Characters](../tree/master/Game/LeagueData/Characters) - specific characters stuff (spells, passive, attacks, walking, etc.)
		- [Items](../tree/master/Game/LeagueData/Items) - specific items stuff (active, passive, strength, etc.)
		- [Summoners](../tree/master/Game/LeagueData/Summoners) - summoner spells stuff (flash, heal, etc.)
	- [Game/Initializers](../tree/master/Game/Initializers)
		- [Game/Initializers/Game](../tree/master/Game/Initializers/Game.js) - starting game stuff
		- [Game/Initializers/Team](../tree/master/Game/Initializers/Team.js) - creating teams stuff


- [GameObjects](../tree/master/GameObjects)
	- [GameObjects/GameObject](../tree/master/GameObjects/GameObject.js) this file contains basic game object, should be extended to basically every possible object in game which needs to have own position or netId (identificator)
		- [Units](../tree/master/GameObjects/Units/Unit.js) ([Inhibitor](../tree/master/GameObjects/Units/Inhibitor.js), [Minion](../tree/master/GameObjects/Units/Minion.js), [Monster](../tree/master/GameObjects/Units/Monster.js), [Nexus](../tree/master/GameObjects/Units/Nexus.js), [Player](../tree/master/GameObjects/Units/Player.js), [Turret](../tree/master/GameObjects/Units/Turret.js), [Unit](../tree/master/GameObjects/Units/Unit.js))
		- [Missiles](../tree/master/GameObjects/Missiles/Missile.js) ([Dummytarget](../tree/master/GameObjects/Missiles/Dummytarget.js), [Skillshot](../tree/master/GameObjects/Missiles/Skillshot.js), [Targetedshot](../tree/master/GameObjects/Missiles/Targetedshot.js))
		- [Others](../tree/master/GameObjects/Others) ([Barrack](../tree/master/GameObjects/Others/Barrack.js) (minion spawner), [JungleCamp](../tree/master/GameObjects/Others/JungleCamp.js), [Shop](../tree/master/GameObjects/Others/Shop.js))
	- [GameObjects/Traits](../tree/master/GameObjects/Traits) - can be used to extend classes ([usage example](../tree/master/GameObjects/Units/Player.js#L42))
		- they are segregated by categories like [IAttackable](../tree/master/GameObjects/Traits/IAttackable.js), [IMovable](../tree/master/GameObjects/Traits/IMovable.js) and more..
		- by extending like that, we can use this methods directly in the same object (for example you can use `this.heal(hp)` in [Player](../tree/master/GameObjects/Units/Player.js) which are defined in [IDefendable](../tree/master/GameObjects/Traits/IDefendable))
	- [EventEmitter](https://nodejs.org/api/events.html) - also important to mention that we can use events on `GameObjects`
	- [GameObjects/Filters](../tree/master/GameObjects/Filters) (probably will be changed) here we have filters to use in `GameObjects` with `this.Filters([PositionHelper type]).[methods from _Filters and /Functions/PositionHelper]`


- [Handlers](../tree/master/Handlers) - how program should respond to specific packet


- [Packets](../tree/master/Packets) - packet structures (S2C - server to client, C2S - client to server)


- [tools](../tree/master/tools) - atm most important is [packet-inspector](../tree/master/tools/packet-inspector) which we can use to:
	- inspect packets - run packet-inspector, open your browser, load packet replays
	- parse packets - run packet-inspector, open your browser, click `add packet` and paste hex data
	- monitor packets - run packet-inspector, open your browser, then run server, packets from server will appear in your browser in real time

## sending packets
- initializing packet
	```
	var packet = global.Network.createPacket('PacketName');

	// probably will be changed to:
	// var PacketName = require('/Packets/S2C/PacketName')
	// var packet = new PacketName();
	```
- setting packet properties
	```
	//packet.netId = this.netId;
	packet.someProperty = 1234;
	```
- sending packet (these functions exists but aren't finished yet)
	```
	// sending packet to everyone
	this.sendTo_everyone(packet);

	// sending packet to specific player
	this.sendTo_self(packet);

	// sending packet to players which has vision on you
	this.sendTo_vision(packet);

	// sending packet to team
	this.sendTo_team(packet);
	```
