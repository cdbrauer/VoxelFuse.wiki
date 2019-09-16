Initialized from a model data array, materials array, and xyz location coordinates. Each model also stores the number of components present and an array of component labels.

    def __init__(self, voxels, materials, x_coord = 0, y_coord = 0, z_coord = 0):
        self.x = x_coord
        self.y = y_coord
        self.z = z_coord
        self.materials = materials
        self.voxels = voxels
        self.numComponents = 0
        self.components = np.zeros_like(voxels)