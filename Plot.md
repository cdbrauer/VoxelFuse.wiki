Initialized from a Mesh object and variables with settings for grids and edges.

    def __init__(self, mesh, grids = False, drawEdges=True, edgeColor=(0, 0, 0, 0.5)):
        self.mesh = mesh
        self.grids = grids
        self.drawEdges = drawEdges
        self.edgeColor = edgeColor
        self.widget = None

***

### show(self)

Generate an display widget based on the plot settings and display it.

    app1 = qg.QApplication(sys.argv)
    plot1 = Plot(mesh1)
    plot1.show()
    app1.processEvents()
    app1.exec_()

***

### export(self, filename)

Saves a screenshot of the last generated plot widget to disk with the specified name and file format.

    app1 = qg.QApplication(sys.argv)
    plot1 = Plot(mesh1)
    plot1.show()
    app1.processEvents()
    plot1.export('result.png')
    app1.exec_()