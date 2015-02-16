	object registry = {
		int cellCount
		int containerCount
		cell1 object, cell2 object, etc.
			string name
			int serial
			int xCoord
			int yCoord
			delete()
				When an object is thus deleted, its serial# will not be reused.
	container1 object, container2 object, etc.
		function addCell()

`save()` just stores the registry object. Future versions will transmit this to a server and receive a storage URL in response.

`load()` erases all existing cells and containers, overwrites the old registry object, then recreates the cells and containers sequentially.
