## Features
- Loads and renders point cloud datasets and generates an octree for level-of-detail
- Generated octree is saved as .octree file in the Octrees folder for faster loading
- View the octree nodes in three different modes
  - Splats: circular overlapping billboards with weighted cluster colors and normals that approximate the surface of the point cloud
  - Bounding Cubes: inspect size and position of the octree nodes, the color is the average color of all the points assigned to this node
  - Normal Clusters: inspect color and weight of the four normal clusters that were computed for each node with the k-means algorithm
- GPU octree traversal using a compute shader
- View Frustum Culling and Backface Culling
- Blending the colors of overlapping splats
- Octree level selection
- Phong Lighting

## Remarks
- Octree files larger than ~4GB are not supported by the engine, lower the maxOctreeDepth parameter in the _Settings.txt_ file to generate a smaller file
- When changing the maxOctreeDepth parameter in the _Settings.txt_ file you have to delete the old .octree files in the Octrees folder in order to generate a new octree. Otherwise the engine will just load the old file with the old octree depth.