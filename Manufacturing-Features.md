### projection(self, direction)

Returns a model that includes all voxels within the workspace that contain material or that lie in the specified direction with respect to a voxel that contains material.

    modelResult = model1.projection('down')

### keepout(self, method)

The keep-out region for a given process and part represents material which the process may not modify while creating the part. This feature primarily applies to subtractive processes. It includes material that will be present in the final part and regions of the workspace that cannot be accessed without affecting this material. In general, additive processes will have no keep-out region because they deposit material from the bottom up. 

    modelResult = model1.keepout(method='mill')

### clearance(self, method)

The clearance region for a given process and part represents regions that will be affected by the process acting on the part. Clearance can be used to identify regions of a model that
conflict with the manufacturing of another model.

    modelResult = model1.clearance(method='3dp')

### support(self, method, r1=1, r2=1, plane='xy')

Returns the regions where support material may be added to an object as characterized by the process that is used to remove the supports. The parameter r1 is used to determine areas where support is ineffective based on proximity to empty regions that are inaccessible to the removal process. The parameter r2 represents the desired thickness of the support material.

    modelResult = model1.support('laser')

### userSupport(self, support_model, method, r1=1, r2=1, plane='xy')

Returns the intersection of the supportable region and a user support model.

    modelResult = model1.userSupport(model2, 'laser')

### web(self, method, r1=1, r2=1, layer=-1)

Web represents scrap material that surrounds a device. It can be used in the creation of supports or
layer alignment fixtures. The parameters r1 and r2 represent the distance from the surface of the
part to the inside of the web and the width of the web, respectively.

    modelResult = model1.web('laser', 1, 5)