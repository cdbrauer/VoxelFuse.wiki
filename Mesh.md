Initialized from arrays containing model data, mesh vertices, mesh colors, and mesh triangles.

    def __init__(self, input_model, verts, verts_colors, tris):
        self.verts = verts
        self.colors = verts_colors
        self.tris = tris
        self.model = input_model

***

### fromVoxelModel(cls, voxel_model)

Returns a Mesh object generated from a VoxelModel object

    mesh1 = Mesh.fromVoxelModel(model1)

***

### export(self, filename)

Saves a copy of the mesh to disk with the specified name and file format.

    mesh1.export('result.stl')