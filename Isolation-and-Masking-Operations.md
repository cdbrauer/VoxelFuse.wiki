### isolateMaterial(self, material)

Returns a model with only voxels that contain the specified material. Material input is an index corresponding to the table in materials.py

Example:

	model2 = model1.isolateMaterial(4)

***

### isolateLayer(self, layer)

Returns a model with only voxels that are included in a specific layer

	model2 = model1.isolateLayer(8)

***

### isolateComponent(self, component)

Returns a model with only voxels that have the specified component label. Labels must first be updated using the getComponents function.

    model1.getComponents()
    component3 = model1.isolateComponent(3)

***

### getUnoccupied(self)

Returns a mask of voxels that are unoccupied. A material can be assigned to the mask using the setMaterial or setMaterialVector commands.

This operation can also be applied using the ~ operator.

	model2 = model1.getUnoccupied()
	model2 = ~model1

***

### getOccupied(self)

Returns a mask of voxels that are occupied.

***

### getBoundingBox(self)

Returns a mask of voxels that within the bounding box of a model.

***

### setMaterial(self, material)

Returns a model with all occupied voxels in the input model set to the specified material index.

	model2 = model1.getBoundingBox()
	model3 = model2.setMaterial(2)

***

### setMaterialVector(self, material\_vector)

Returns a model with all occupied voxels in the input model set to the specified material vector.

	material_vector = np.zeros(len(materials) + 1)	# Length of materials table +1
    material_vector[0] = 1		# Set a to 1
    material_vector[3] = 0.3	# Set material 3 to 30%
    material_vector[4] = 0.7	# Set material 4 to 70%
    model2 = model1.setMaterialVector(material_vector)