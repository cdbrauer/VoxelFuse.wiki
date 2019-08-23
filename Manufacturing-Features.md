### projection(self, direction)

    modelResult = model1.projection('down')

### keepout(self, method)

    modelResult = model1.keepout(method='mill')

### clearance(self, method)

    modelResult = model1.clearance(method='3dp')

### support(self, method, r1=1, r2=1, plane='xy')

    modelResult = model1.support('laser')

### userSupport(self, support_model, method, r1=1, r2=1, plane='xy')

    modelResult = model1.userSupport(model2, 'laser')

### web(self, method, r1=1, r2=1, layer=-1)

    modelResult = model1.web('laser', 1, 5)