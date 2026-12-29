# tb3_task6_nav (Task 6: Localization & Navigation)

## Map
Uses `tb3_task5_slam_2d/maps/good_map.yaml` and `good_map.pgm`.

## Launch Nav2 + AMCL
```bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_navigation2 navigation2.launch.py \
  use_sim_time:=True \
  map:=$HOME/ros2_ws/src/tb3_task5_slam_2d/maps/good_map.yaml \
  params_file:=$HOME/ros2_ws/src/tb3_task6_nav/config/nav2_params_baseline.yaml
Create `docs/task6_note.md` summarizing what you ran:
```bash
cat <<'EOF' > docs/task6_note.md
# Task 6 Note: Localization and Navigation

- **AMCL Localization:** Initialized with 2D Pose Estimate on `good_map.yaml`, drove with teleop until particle cloud converged and `/scan` aligned with walls.
- **Costmap Inflation Tuning:** Compared `inflation_radius` changes (`0.2` m vs. `0.85` m in `config/`); observed fainter purple inflation halo at `0.2` m and heavier/darker purple halo at `0.85` m.
- **Recovery Tests:**
  - **Temporary block (Test A):** Replanned and reached the goal, with extra delay.
  - **Permanent block (Test B):** Retried and aborted in cases where no valid path remained.
