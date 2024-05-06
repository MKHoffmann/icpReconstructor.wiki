# Torch Curve Models

Torch Curve Models are the way we describe the parameteric 3D curve that at the end should model the continuum robot's backbone.
To handle the parameters, Torch Curve Model base classes have to inherit from `nn.Module` from the Pytorch package.
The forward function of these base-classes takes as the argument the arc-length at which to evaluate the model and returns the corresponding points in 3D.
We use most of the time the TorchMovingFrame class, that integrates the moving frame ODE to compute the positions `p` and return their values.