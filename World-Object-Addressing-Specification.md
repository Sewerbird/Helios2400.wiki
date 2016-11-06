#WorldObjects

**WorldObjects** fall into two types: **Addressables** and **Placeables**

WorldObjects have four relationships: SituatedAt, Contains, Colocated, and Neighbours

WorldObjects all have IDs.

Addressables may **Neighbour** each other. Addressables may not Neighbour themselves

Placeables may be **SituatedAt** an Addressable: the Addressable Contains the Placeable in this case.

Placeables that are SituatedAt the same Addressable are considered to be **Colocated**.

At load time, an adjacency list is constructed from the Addressables.

At load time, the adjacency list is augmented by a list of Placeables SituatedAt the Addressable

````

Scenario = {
	Pluto_Orbit1 = {
		Neighbors = {Triton_Orbit1, Makemake_Orbit1, Pluto_Map1, ... , Pluto_MapN}
		Contains = {Placeable1, ... , PlaceableN}
	},
	Triton_Orbit1 = {
		Neighbors = {Pluto_Orbit1, Titania_Orbit1, Triton_Map1, ... , Triton_MapN}
		Contains = {Placeable1, ... , PlaceableN}
	},
	...
}
````

A **Planet** is defined as a collection of terrain Addressables, a set of orbit Addressables, and adjacent Planets. The terrain and orbit Addressables may have Placeables as desired.

A **Tile** is defined as an Addressable with a Terrain component. **Terrain** impacts movement in/out of the Addressable