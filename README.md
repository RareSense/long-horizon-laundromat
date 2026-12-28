# Long-horizon laundromat shift (Unitree G1 + Dex1, Isaac Sim 6.2)

A Unitree **G1 humanoid with Dex1 parallel grippers** works a shift in a full-size simulated laundromat in **Isaac Sim 6.2**,
as **one continuous episode of 5 h 05 min** with **93 different tasks**: it sorts customer orders into rows and
towers, loads and empties washers and dryers, presses their start buttons, wipes tables, picks rubbish off the floor,
empties pails into the big bin and pushes a trolley. Every task starts where the one before it ended.

[![Watch the timelapse](timelapse/preview.gif)](timelapse/laundromat_timelapse.mp4)

*The full 5 h 05 min in 104 seconds (about 500x, slowed to 1x speed for nine tasks, from loading the small machine to building the towel tower). Click for the full
timelapse in 1080p.*

The robot is operated by our own controller.

## The episode

| | |
|---|---|
| Length | 5 h 05 min 15 s, one continuous recording |
| Tasks | 93, each with its own goal |
| Tasks at washers and dryers | 27 |
| Pieces put into machines / taken out / machines started | 34 / 17 / 20 |
| Laundry | rolled towels, cloths and socks, simulated as rigid bodies |
| Objects picked from tables / from the floor | 200 / 19 |
| Distance walked | about 3 km |
| Robot | Unitree G1, two Dex1 parallel grippers |
| Simulator | Isaac Sim 6.2; the films are rendered from the recorded simulation states (RTX, DLSS) |

The first 8 min 50 s are sorting work at one table; the task list starts after it.

## Films

Four synchronised cameras, frame for frame the same timeline.

| camera | resolution | fps | frames | size |
|---|---|---|---|---|
| fixed corner camera, whole laundromat | 3840x2160 | 33.33 | 610,497 | 18.1 GB |
| robot head camera | 1440x1080 | 33.33 | 610,497 | 12.6 GB |
| left hand camera | 1440x1080 | 33.33 | 610,497 | 13.9 GB |
| right hand camera | 1440x1080 | 33.33 | 610,497 | 14.0 GB |

Full-quality downloads (HEVC, no re-encoding), in parts of about 25 minutes. Play them in order; they join without a gap.

| part | corner camera | head camera | left hand | right hand |
|---|---|---|---|---|
| 1 | [from 0:00:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part01.mp4) (1.5 GB) | [from 0:00:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part01.mp4) (0.9 GB) | [from 0:00:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part01.mp4) (1.0 GB) | [from 0:00:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part01.mp4) (1.1 GB) |
| 2 | [from 0:25:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part02.mp4) (1.5 GB) | [from 0:25:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part02.mp4) (1.1 GB) | [from 0:25:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part02.mp4) (1.1 GB) | [from 0:25:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part02.mp4) (1.1 GB) |
| 3 | [from 0:50:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part03.mp4) (1.5 GB) | [from 0:50:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part03.mp4) (1.0 GB) | [from 0:50:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part03.mp4) (1.1 GB) | [from 0:50:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part03.mp4) (1.2 GB) |
| 4 | [from 1:15:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part04.mp4) (1.6 GB) | [from 1:15:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part04.mp4) (1.1 GB) | [from 1:15:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part04.mp4) (1.2 GB) | [from 1:15:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part04.mp4) (1.2 GB) |
| 5 | [from 1:40:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part05.mp4) (1.5 GB) | [from 1:40:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part05.mp4) (1.1 GB) | [from 1:40:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part05.mp4) (1.2 GB) | [from 1:40:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part05.mp4) (1.2 GB) |
| 6 | [from 2:05:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part06.mp4) (1.5 GB) | [from 2:05:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part06.mp4) (1.1 GB) | [from 2:05:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part06.mp4) (1.2 GB) | [from 2:05:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part06.mp4) (1.2 GB) |
| 7 | [from 2:30:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part07.mp4) (1.5 GB) | [from 2:30:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part07.mp4) (1.1 GB) | [from 2:30:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part07.mp4) (1.2 GB) | [from 2:30:01](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part07.mp4) (1.2 GB) |
| 8 | [from 2:55:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part08.mp4) (1.5 GB) | [from 2:55:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part08.mp4) (1.1 GB) | [from 2:55:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part08.mp4) (1.2 GB) | [from 2:55:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part08.mp4) (1.2 GB) |
| 9 | [from 3:20:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part09.mp4) (1.4 GB) | [from 3:20:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part09.mp4) (1.0 GB) | [from 3:20:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part09.mp4) (1.1 GB) | [from 3:20:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part09.mp4) (1.1 GB) |
| 10 | [from 3:45:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part10.mp4) (1.5 GB) | [from 3:45:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part10.mp4) (1.0 GB) | [from 3:45:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part10.mp4) (1.1 GB) | [from 3:45:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part10.mp4) (1.1 GB) |
| 11 | [from 4:10:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part11.mp4) (1.4 GB) | [from 4:10:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part11.mp4) (1.0 GB) | [from 4:10:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part11.mp4) (1.1 GB) | [from 4:10:02](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part11.mp4) (1.1 GB) |
| 12 | [from 4:35:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part12.mp4) (1.4 GB) | [from 4:35:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part12.mp4) (1.0 GB) | [from 4:35:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part12.mp4) (1.2 GB) | [from 4:35:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part12.mp4) (1.2 GB) |
| 13 | [from 5:00:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/1_corner_part13.mp4) (0.3 GB) | [from 5:00:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/2_head_part13.mp4) (0.2 GB) | [from 5:00:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/3_left_hand_part13.mp4) (0.2 GB) | [from 5:00:00](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/4_right_hand_part13.mp4) (0.2 GB) |

![The four cameras](look/four_cameras.jpg)

## Folder map

```
README.md              this file
data/episode/          the recorded episode
  layout.npz           names of all joints and objects, object poses at the start
  task_NN_*/           one folder per task, in order
    task.json          the task in words, its goal, its frames, its steps, which objects moved from where to where
    states/            full simulation state of every frame, 33.33 Hz (chunk_*.npz, 1000 frames each)
    steps/NNN_*/       one folder per step ("pick up can from the floor", "walk", ...)
      meta.json        the step in words, first and last frame
      state.npz        state of the robot and all objects at the end of the step
      look_head.jpg, look_room.jpg   head camera and corner camera at that moment
dataset/laundromat_g1_dex1/   the episode as training data (LeRobot v2.1) with four camera videos per task
docs/                  task list (tasks.csv, task_timeline.json)
look/                  stills
timelapse/             the timelapse
```

`task_00` is the sorting work at the first table, `task_01` to `task_93` are the tasks below, `task_94` is the task under
way when the films end.

## Recorded states

610,497 frames, frame for frame the same timeline as the films, 0.03 s per frame.

```python
import numpy as np
z = np.load("data/episode/task_06_wipe_the_free_window_tables/states/chunk_00000_f0044147.npz")
print(z["joint_position"].shape)   # frames x 33 joints
```

| array | shape | content |
|---|---|---|
| `frame`, `time` | T | frame number in the films, seconds |
| `root_pose` | T x 7 | pelvis position (m) and quaternion x, y, z, w |
| `root_velocity` | T x 6 | pelvis linear (m/s) and angular (rad/s) velocity |
| `joint_position`, `joint_velocity`, `joint_torque` | T x 33 | all joints including the gripper fingers, order in `layout.npz` |
| `arm_command` | T x 14 | position command of the arm joints (rad) |
| `table_objects` | T x 19 x 13 | things at the first table: pose (7), linear and angular velocity (6) |
| `moving_objects` | T x M x 13 | the other things and machine doors that move during the task: pose (7), velocities (6) |
| `moving_object_index` | M | their rows in `store_object_names` of `layout.npz` |

Gripper finger joints are in metres and newtons, all other joints in radians and newton metres.
All states in one download: [motion_data.zip](https://github.com/RareSense/long-horizon-laundromat/releases/download/v1.0/motion_data.zip) (0.7 GB).

## Training data

`dataset/laundromat_g1_dex1/` is the episode in **LeRobot v2.1** format: **94 episodes**, one per task, **608,138 frames
at 33.33 fps (5.07 h)**, each with its task in words. Concatenated in order they are the continuous recording.

- `observation.state` (40): pelvis position + quaternion w, x, y, z and the 33 joint positions.
- `observation.velocity` (39), `observation.effort` (33): pelvis and joint velocities, joint torques.
- `action` (33): the next frame's joint positions. `action.arm_command` (14): the recorded position command of the arm joints.
- `step_index`: the step inside the task; its words are in `meta/steps.jsonl`.
- Videos per episode: `head`, `left_hand`, `right_hand` 640x480 and `room` 854x480, exactly as many frames as rows.

## Tasks

"start" = timecode in the films. The same list with frame numbers: [docs/tasks.csv](docs/tasks.csv).

| # | task | start | length |
|---|---|---|---|
| 1 | Pick the rubbish off the floor of the work aisle and throw it into the small bin | 0:08:50 | 3:43 |
| 2 | Order 2: gather the damp towels and socks from the window tables into the laundry basket | 0:12:34 | 3:35 |
| 3 | Big washer 4 has stood shut since yesterday: open it, see that the drum is empty, shut it and let it rinse | 0:16:10 | 1:08 |
| 4 | Collect the socks lost on the floor between the tables and bring them to the lost property table | 0:17:18 | 2:51 |
| 5 | Set the drinks out for the waiting customers: cups and can from the end of the middle window table to its front end, in a row | 0:20:10 | 1:53 |
| 6 | Wipe the free window tables | 0:22:04 | 2:06 |
| 7 | Clean up around the big bin: floor of the front hall and the west table | 0:24:10 | 3:49 |
| 8 | Order 6: take a dry heap apart: the navy socks on end and the towels in line at the next place, the red pair stays matched where the heap was | 0:28:00 | 3:26 |
| 9 | Order 5: take the drop-off heap apart: face cloths to the end of the table, the four towels built into one tower, the socks matched | 0:31:26 | 2:50 |
| 10 | Hand out soap samples: one carton on each of three customer tables | 0:34:16 | 3:31 |
| 11 | Two single socks on the far table: look for their partners on the corner tables and lay them together | 0:37:47 | 2:33 |
| 12 | Clear the breakfast mess off the second corner table: cans to one side, cup and paper away, table wiped | 0:40:21 | 3:55 |
| 13 | Second aisle: gather the rubbish of floor and third table in the pail, carry the pail to the big bin, tip it out and bring it back | 0:44:16 | 4:54 |
| 14 | Deposit cans: fetch the cans from the third table and the floor of the second aisle to the others and close them up to one row of six | 0:49:11 | 2:21 |
| 15 | Order 7: bring the customer's scattered laundry together, build a tower of four towels, lay the cloths before it, pack the socks pair by pair into the pail | 0:51:32 | 5:18 |
| 16 | Order 10: the sock customer: match six socks of three colours on the first long table and set one of each pair on end to show the colours | 0:56:50 | 1:40 |
| 17 | Order 8: receive a heap at the third table: wipe the place beside it, part the light pieces from the dark ones and lay both in rows | 0:58:31 | 4:32 |
| 18 | South hall: clear the floor and the first long table of cans, cups and paper | 1:03:04 | 4:40 |
| 19 | South hall: wipe the long table and put the three soap bottles back in line | 1:07:44 | 2:22 |
| 20 | Orders 11 and 12 got mixed up: carry the sand towel over to order 11, take the white one there and bring it back to order 12 | 1:10:06 | 4:30 |
| 21 | Order 12: the student has to catch the train: bring all five pieces from the second long table to the one at the exit of the hall and line them up by kind | 1:14:37 | 4:11 |
| 22 | Order 12 at the way out: build a tower: the two white towels below, the mint socks side by side on top | 1:18:48 | 1:49 |
| 23 | Before the evening guests: paper and cup from the third table, then the two papers by the entrance into the big bin | 1:20:37 | 5:05 |
| 24 | Order 5: set the four matched socks on end like soldiers so that the customer sees every colour | 1:25:42 | 1:00 |
| 25 | The laundry in dryers 2 and 3 is hot: open both doors and let them air | 1:26:42 | 0:56 |
| 26 | Lost property: match six socks by colour, one of each pair in each hand, and pack them pair by pair into the pail on the west table | 1:27:39 | 2:28 |
| 27 | Clear the drinks away into the trolley and park it at the end of the window for the night | 1:30:07 | 3:37 |
| 28 | Make the far table free for a big family wash: the single socks to the front table, then wipe it | 1:33:45 | 6:22 |
| 29 | Order 7: take the top layer off the tower and set the two towels on end beside it | 1:40:08 | 2:16 |
| 30 | Warm up dryer 5 for the evening guests: look inside, shut it, start it | 1:42:24 | 1:53 |
| 31 | Order 6: the red pair is paid: pack it into the pail at the window | 1:44:18 | 1:11 |
| 32 | Shelf for tomorrow: fetch the soap cartons from the customer tables and set them up on end on the wiped far table | 1:45:30 | 3:13 |
| 33 | Order 3: bring the four face cloths from two window tables together on the first window table | 1:48:43 | 2:22 |
| 34 | Lay a face cloth ready at each of two places of the south hall | 1:51:06 | 3:10 |
| 35 | South hall: move the three soap bottles to the third long table for the big order | 1:54:17 | 1:39 |
| 36 | Order 10: the mint pair goes into the pail of matched socks on the second long table | 1:55:56 | 1:50 |
| 37 | Order 10: the navy pair waits at the way out: carry it to the last long table and set both on end | 1:57:47 | 1:56 |
| 38 | Lost property goes on show: carry the pail with the found socks from the front table to the window | 1:59:43 | 1:55 |
| 39 | Deposit cans go back: pack four cans into the empty pail and set it at the window for the driver | 2:01:39 | 2:25 |
| 40 | Order 12 is taken apart again: the mint socks off the tower into the pail, both white towels on end | 2:04:04 | 3:02 |
| 41 | Nobody missed the navy socks from the sorting table: they go into the lost property pail at the window | 2:07:07 | 1:57 |
| 42 | The found pairs go to the window: the red and the charcoal pair, one sock of each on end so that they are seen | 2:09:04 | 3:35 |
| 43 | The driver does not come: tip the cans into the big bin and put the empty pail back at the window | 2:12:39 | 2:14 |
| 44 | The second pail is needed at the third table: carry the empty pail over from the corner table | 2:14:54 | 0:58 |
| 45 | Two cans are left over: collect them and put them into the pail at the third table | 2:15:52 | 0:52 |
| 46 | Order 3 is asked for: carry the four face cloths two by two from the window to the front table | 2:16:45 | 3:15 |
| 47 | Closing time at the window: the found socks go colour by colour into the window pail | 2:20:00 | 2:19 |
| 48 | Soap for the early customers: carry two bottles to the very first long table | 2:22:19 | 2:08 |
| 49 | South hall: the pail with the sorted socks goes to another long table, where the customers pass | 2:24:28 | 1:54 |
| 50 | Order 12 is fetched from the main hall: carry the two white towels to the far table and set them on end there | 2:26:23 | 2:26 |
| 51 | Order 8: carry the light half to the last window table and build a tower: two towels below, the mint sock on top | 2:28:50 | 2:39 |
| 52 | Dryers 2 and 3 have aired long enough: shut both doors and warm them up for the evening | 2:31:29 | 1:43 |
| 53 | Order 10: the last pair, navy, goes from the way out into the pail of matched socks | 2:33:13 | 1:51 |
| 54 | Order 6 is collected at the window: bring both towels and the navy socks over and set the towels on end | 2:35:04 | 3:40 |
| 55 | Order 8 goes with the trolley: lay the two light towels in it and push it along the window to the door | 2:38:45 | 1:39 |
| 56 | Order 6: it takes too much room: towels on end on the next window table, navy socks side by side as a pair | 2:40:25 | 1:30 |
| 57 | Order 6 is collected at the front: carry its two towels over from the window and set them on end | 2:41:56 | 1:31 |
| 58 | Single socks: wash the ones from the front table together with the mint one in big washer 6 | 2:43:27 | 8:43 |
| 59 | Order 6: the navy pair joins the red one in the pail at the window | 2:52:10 | 1:45 |
| 60 | Collect four soap bottles left on the tables and set them up in a row in the middle of the sorting table | 2:53:55 | 2:11 |
| 61 | Night wash: gather the four used cleaning cloths from the tables all over the shop and wash them in big washer 2 | 2:56:07 | 6:00 |
| 62 | Order 7 leaves the south hall: carry the four towels to the last window table and build a tower of three, the fourth stays beside it | 3:02:07 | 8:14 |
| 63 | Order 8: the rinse of big washer 4 is over, the dark half goes in | 3:10:22 | 6:22 |
| 64 | Third table after the rush: wipe both long sides where the orders lay and leave the cloth there | 3:16:45 | 2:31 |
| 65 | Order 10 is asked for at the front: bring the red pair from the south hall and match it there | 3:19:16 | 4:01 |
| 66 | Order 5: wash it, light and dark apart: the light half into big washer 1, the dark half into big washer 3 | 3:23:18 | 8:41 |
| 67 | Order 8: the dark half is washed: navy socks and two dark towels out of big washer 4, the towels on end on the first corner table | 3:32:00 | 6:35 |
| 68 | Big washer 4 smells damp after the dark wash: open the door wide and leave it open so that the drum dries | 3:38:36 | 0:58 |
| 69 | Big washer 4 is dry inside: shut the door and let it run empty once | 3:39:34 | 0:30 |
| 70 | Order 3: the four face cloths are washed before they are handed out: from the front table into big washer 5 | 3:40:05 | 5:50 |
| 71 | The single red sock is washed: out of big washer 6 and onto the second corner table; the other socks stay in for the next wash | 3:45:56 | 2:57 |
| 72 | Order 5: big washer 3 is done: a forgotten face cloth comes out first, then the two dark towels, on end on the third table to cool | 3:48:53 | 8:36 |
| 73 | Order 12: a coffee stain on both white towels: from the far table into big washer 3 | 3:57:29 | 4:09 |
| 74 | Two of the four cleaning cloths are clean: out of big washer 2, one to the second corner table and one to the third table; the other two run once more | 4:01:38 | 4:18 |
| 75 | Order 6 comes back: a spot on its two towels: from the front table into big washer 4 | 4:05:57 | 3:03 |
| 76 | Order 5: the light wash is through: out of big washer 1 and in a row on the sorting table | 4:09:00 | 4:54 |
| 77 | Order 7: juice was spilled over the two grey towels: from the window back into big washer 1 | 4:13:54 | 3:12 |
| 78 | Order 10 looks for a third red sock: carry the red pair from the front table beside the washed one, three in line | 4:17:07 | 1:54 |
| 79 | Two clean face cloths for the window seats: one onto the first and one onto the middle window table | 4:19:01 | 1:49 |
| 80 | The navy socks join the left over socks in big washer 6 and the machine is started | 4:20:50 | 2:55 |
| 81 | Order 5 is folded: set its two light towels on end in the middle of the sorting table for the customer | 4:23:46 | 1:32 |
| 82 | The customer of order 5 is at the door: light towels and mint socks to the front table, towels on end, socks as a pair | 4:25:18 | 2:37 |
| 83 | Order 8: the dark towels are dry too: lay them in the trolley with the light ones | 4:27:55 | 1:34 |
| 84 | Order 7: the juice is out: both grey towels from big washer 1 to the third table, on end | 4:29:30 | 6:30 |
| 85 | End of the shift: collect the cleaning cloths from the third table and lay them together on the sorting table for the morning | 4:36:00 | 3:12 |
| 86 | The day is over: the two dirty cleaning cloths from the sorting table go into big washer 1 | 4:39:13 | 3:30 |
| 87 | Order 12: the first white towel is clean: out of big washer 3 and onto the third table; the other one goes round once more | 4:42:44 | 3:39 |
| 88 | Order 7 is whole again: the sand towels come from the window and all four become one tower on the third table | 4:46:23 | 2:50 |
| 89 | The trolley with order 8 is rolled on along the window, out of the way of the last window table | 4:49:14 | 0:42 |
| 90 | Order 6: the white towel is clean: out of big washer 4 and onto the first corner table; the blue one stays in for a second wash | 4:49:56 | 3:18 |
| 91 | Dark colours together: the three red socks of order 10 join the blue towel in big washer 4 and the machine is started | 4:53:15 | 4:33 |
| 92 | Order 12: the clean white towel is still damp: from the third table into dryer 5 and start it | 4:57:48 | 3:30 |
| 93 | A cleaning cloth is needed again: one comes out of big washer 1 and onto the second corner table, the other one stays in | 5:01:19 | 2:45 |
