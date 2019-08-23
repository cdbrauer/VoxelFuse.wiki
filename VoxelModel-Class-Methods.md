### fromVoxFile(cls, filename, x = 0, y = 0, z = 0)

Returns a VoxelModel object created from an imported .vox file. x, y, and z arguments will set the import location of the model.

	model1 = VoxelModel.fromVoxFile('cylinder-red.vox', 0, 5, 0)

***

### fromMeshFile(cls, filename, x = 0, y = 0, z = 0)

Returns a VoxelModel object created from an imported .stl file. x, y, and z arguments will set the import location of the model.

	model1 = VoxelModel.fromMeshFile('center.stl', 67, 3, 0)

***

### emptyLike(cls, voxel_model)

Returns an empty model with the same size as the input model

***

### copy(cls, voxel_model)

Returns a copy of a model