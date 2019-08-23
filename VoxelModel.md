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
1. [Class Methods](https://github.com/Team-Automata/Multi-Material-Manufacturing-Process-Planning-Tools/wiki/VoxelModel-Class-Methods)
2. [Model Property Updates](https://github.com/Team-Automata/Multi-Material-Manufacturing-Process-Planning-Tools/wiki/Model-Property-Updates)
3. [Isolation/Masking Operations](https://github.com/Team-Automata/Multi-Material-Manufacturing-Process-Planning-Tools/wiki/Isolation-and-Masking-Operations)
4. [Solid Geometry Operations](https://github.com/Team-Automata/Multi-Material-Manufacturing-Process-Planning-Tools/wiki/Solid-Geometry-Operations)
5. [Material Interface Modification](https://github.com/Team-Automata/Multi-Material-Manufacturing-Process-Planning-Tools/wiki/Material-Interface-Modification)
6. [Cleanup Operations](https://github.com/Team-Automata/Multi-Material-Manufacturing-Process-Planning-Tools/wiki/Cleanup-Operations)
7. [Manufacturing Features](https://github.com/Team-Automata/Multi-Material-Manufacturing-Process-Planning-Tools/wiki/Manufacturing-Features)
