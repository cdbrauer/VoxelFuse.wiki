### removeNegatives(self)

Returns a model with any negative material values removed (these have no physical meaning)

    model2 = model1.removeNegatives()

### scaleValues(self)

Returns a model with material values scaled so that voxels will contain 100% material while maintaining the ratio between all materials

    model2 = model1.scaleValues()

### scaleNull(self)

Returns a model with null values scaled so that all voxels contain 100% material

    model2 = model1.scaleNull()

### rotate(self, angle, axis = 'z')

Returns a model that is rotated about the specified axis (x, y, or x) by the specified angle

    model2 = model1.rotate(30, 'x')

### rotate90(self, times = 1, axis = 'z')

Returns a model that is rotated 90 degrees the specified number of times about the specified axis (x, y, or x)

    model2 = model1.rotate90(2, 'y')  # Rotate 180 degrees about y

