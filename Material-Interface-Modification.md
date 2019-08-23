### blur(self, radius=1)

Apply a Gaussian blur with the defined radius to the entire model.

	model2 = model1.blur(2)

***

### blurRegion(self, radius, region)

Apply a Gaussian blur with the defined radius to voxels that intersect with the region model. The material of the region model is ignored.

	model2 = model1.blurRegion(3, regionModel)

***

### dither(self, radius=1)

Apply a Gaussian blur with the defined radius to the entire model, then use a dithering algorithm to covert the result to distinct materials..

	model2 = model1.dither(5)