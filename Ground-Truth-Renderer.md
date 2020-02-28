## Features
- Loads and renders different subsets of point clouds
- View the point cloud in different modes
  - Splats: high quality splat rendering of the whole point cloud
  - Points: high quality point rendering of the whole point cloud
  - Neural Network: renders neural network output and loss channel comparison
- Compare to a sparse subset of the point cloud with a different sampling rate
- HDF5 dataset generation containing color, normal and depth images of the point cloud
- Blending the colors of overlapping splats
- Phong Lighting

## Neural Network View Mode:
- Neural network should output the splat rendering from a sparse point rendering input
- The neural network must be loaded from a selected .pt file with _Load Model_
- A description of the input/output channels of the network must be loaded from a .txt file with _Load Description_
- Each entry consists of:
    - String: Name of the channel (render mode)
    - Int: Dimension of channel
    - String: Identifying if the channel is input (inp) or output (tar)
    - String: Transformation keywords e.g. normalization
    - Int: Offset of this channel from the start channel
- Example for a simple description file:
```
[['PointsSparseColor', 3, 'inp', 'normalize', 0], ['SplatsColor', 3, 'tar', 'normalize', 0]]
```
- When a _Loss Function_ is selected
    - Loss between two channels (_Loss Self_ and _Loss Target_) is computed
    - Screen area between these channel renderings can be controlled _Loss Area_

## HDF5 Dataset Generation
- Rendering resolution must currently be a power of 2
- There are two modes for the dataset generation with parameters in the _HDF5 Dataset_ tab
  - Waypoint dataset:
    - Interpolates the camera between the user set waypoints
    - Use the _Advanced_ tab to add/remove a waypoint for the current camera perspective
    - _Preview Waypoints_ shows a preview of the interpolation
    - _Step Size_ controls the interpolation value between two waypoints
  - Sphere dataset:
    - Sweeps the camera along a sphere around the point cloud
    - _Step Size_ influences the amount of viewing angles (0.2 results in ~1000 angles)
    - Theta and Phi Min/Max values define the subset of the sphere to be sweeped
    - Move the camera to the desired distance from the center of the point cloud before generation
- Start the generation process with _Generate Waypoint HDF5 Dataset_ or _Generate Sphere HDF5 Dataset_
    - Make sure that the density and rendering parameters for the _Sparse Splats_ view mode are set according to [Configure the rendering parameters](https://github.com/momower1/PointCloudEngine#configuring-the-rendering-parameters) 
    - The generated file will be stored in the HDF5 directory
    - After generation all the view points can be selected with the _Camera Recording_ slider