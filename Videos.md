# Previous version (v1.0)

https://github.com/user-attachments/assets/b5aa3a52-29db-4bb5-83d8-571219a1c80f

In this version, there was no occupancy grid or path planning. The goal was to used a 3D model of a room and navigate by clicking a point in the room and flying directly to it.

# Current version (v2.0)

## Efficient Path Planning

https://github.com/user-attachments/assets/8e10dcf4-53da-4402-aafb-de7a9017d97a


Now, the map includes an occupancy grid created by tracing upwards from a pointcloud scan (the script to do this is in path_planning/util/create_occupancy_grid.py)

## Obstacle Avoidance With Path Planning

https://github.com/user-attachments/assets/0b149910-d18e-4366-aade-9c40cf671817

By mapping obstacles (buildings) the drone has inherent obstacle avoidance as the grid keeps a safe distance from the buildings. This will be further tuned to avoid clipping. Future iterations of the project will include sensing (LiDAR/CV depending on what ROS supports in sim) to ensure a constant distance from any obstacles.