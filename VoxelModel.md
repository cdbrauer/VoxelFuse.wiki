Initialized from a model data array and xyz location coordinates. Each model also stores the number of components present and an array of component labels.

    def __init__(self, model, x_coord = 0, y_coord = 0, z_coord = 0):
        self.model = model
        self.x = x_coord
        self.y = y_coord
        self.z = z_coord
        self.numComponents = 0
        s = np.shape(model)
        self.components = np.zeros(s[:3])

## Contents:
1. Class Methods
2. Model Property Updates
3. Isolation/Masking Operations
4. Solid Geometry Operations
5. Material Interface Modification
6. Cleanup Operations
7. Manufacturing Features
