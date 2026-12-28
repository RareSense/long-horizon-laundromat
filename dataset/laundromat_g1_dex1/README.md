# laundromat_g1_dex1 (LeRobot v2.1)

A Unitree **G1 humanoid with Dex1 parallel grippers** works a shift in a simulated laundromat (Isaac Sim 6.2). The data is
**one continuous recorded episode**, cut into **94 episodes**, one per task. The robot is operated by our own controller.
The videos are renders of the recorded simulation states.

| | |
|---|---|
| episodes | 94 (episode 0: sorting work at one table; episodes 1 to 93: the tasks of the repo README) |
| frames | 608138 at 33.33 fps (0.03 s per frame) = 5.07 h |
| steps | 1192, each with its action in words (`meta/steps.jsonl`) |
| cameras | `head`, `left_hand`, `right_hand` 640x480, `room` 854x480 (fixed corner camera) |
| robot | Unitree G1 29-DoF + 2 Dex1 grippers (2 prismatic finger joints each), floating base |
| format | `data/chunk-000/episode_*.parquet`, `videos/chunk-000/<camera>/episode_*.mp4`, `meta/` |

Concatenating the episodes in order gives the continuous recording: every episode starts where the one before it ended.

## Features

| feature | size | content |
|---|---|---|
| `observation.state` | 40 | pelvis position (m) and quaternion w, x, y, z, then the 33 joint positions |
| `observation.velocity` | 39 | pelvis linear and angular velocity, then the 33 joint velocities |
| `observation.effort` | 33 | joint torques (Nm), finger joints in N |
| `action` | 33 | the next frame's joint positions, same order as the state |
| `action.arm_command` | 14 | the recorded position command of the arm joints (rad) |
| `step_index` | 1 | the step inside the task, words in `meta/steps.jsonl` |
| `timestamp`, `frame_index`, `episode_index`, `index`, `task_index`, `next.done` | 1 | as usual in LeRobot; `index` is also the frame number in the full-length films |

Joint names are in `meta/info.json`. Finger joints are prismatic, in metres.

## Loading

LeRobot v2.1 (`lerobot` up to 0.3.x): `LeRobotDataset("laundromat_g1_dex1", root="<path>/laundromat_g1_dex1")`.
Newer `lerobot` (dataset format v3.0): convert a copy first with
`python -m lerobot.datasets.v30.convert_dataset_v21_to_v30 --repo-id=laundromat_g1_dex1 --root=<parent folder> --push-to-hub=false`.

## Episodes

| ep | task | start in the films | frames | steps |
|---|---|---|---|---|
| 0 | Sorting work at one table | 0:00:00 | 17693 (8.8 min) | 58 |
| 1 | Pick the rubbish off the floor of the work aisle and throw it into the small bin | 0:08:50 | 7465 (3.7 min) | 18 |
| 2 | Order 2: gather the damp towels and socks from the window tables into the laundry basket | 0:12:34 | 7184 (3.6 min) | 18 |
| 3 | Big washer 4 has stood shut since yesterday: open it, see that the drum is empty, shut it and let it rinse | 0:16:10 | 2283 (1.1 min) | 6 |
| 4 | Collect the socks lost on the floor between the tables and bring them to the lost property table | 0:17:18 | 5726 (2.9 min) | 11 |
| 5 | Set the drinks out for the waiting customers: cups and can from the end of the middle window table to its front end, in a row | 0:20:10 | 3796 (1.9 min) | 11 |
| 6 | Wipe the free window tables | 0:22:04 | 4213 (2.1 min) | 8 |
| 7 | Clean up around the big bin: floor of the front hall and the west table | 0:24:10 | 7643 (3.8 min) | 21 |
| 8 | Order 6: take a dry heap apart: the navy socks on end and the towels in line at the next place, the red pair stays matched where the heap was | 0:28:00 | 6872 (3.4 min) | 17 |
| 9 | Order 5: take the drop-off heap apart: face cloths to the end of the table, the four towels built into one tower, the socks matched | 0:31:26 | 5677 (2.8 min) | 14 |
| 10 | Hand out soap samples: one carton on each of three customer tables | 0:34:16 | 7046 (3.5 min) | 11 |
| 11 | Two single socks on the far table: look for their partners on the corner tables and lay them together | 0:37:47 | 5122 (2.6 min) | 9 |
| 12 | Clear the breakfast mess off the second corner table: cans to one side, cup and paper away, table wiped | 0:40:21 | 7838 (3.9 min) | 15 |
| 13 | Second aisle: gather the rubbish of floor and third table in the pail, carry the pail to the big bin, tip it out and bring it back | 0:44:16 | 9809 (4.9 min) | 24 |
| 14 | Deposit cans: fetch the cans from the third table and the floor of the second aisle to the others and close them up to one row of six | 0:49:11 | 4702 (2.4 min) | 11 |
| 15 | Order 7: bring the customer's scattered laundry together, build a tower of four towels, lay the cloths before it, pack the socks pair by pair into the pail | 0:51:32 | 10609 (5.3 min) | 24 |
| 16 | Order 10: the sock customer: match six socks of three colours on the first long table and set one of each pair on end to show the colours | 0:56:50 | 3366 (1.7 min) | 3 |
| 17 | Order 8: receive a heap at the third table: wipe the place beside it, part the light pieces from the dark ones and lay both in rows | 0:58:31 | 9099 (4.5 min) | 19 |
| 18 | South hall: clear the floor and the first long table of cans, cups and paper | 1:03:04 | 9343 (4.7 min) | 24 |
| 19 | South hall: wipe the long table and put the three soap bottles back in line | 1:07:44 | 4740 (2.4 min) | 10 |
| 20 | Orders 11 and 12 got mixed up: carry the sand towel over to order 11, take the white one there and bring it back to order 12 | 1:10:06 | 9010 (4.5 min) | 7 |
| 21 | Order 12: the student has to catch the train: bring all five pieces from the second long table to the one at the exit of the hall and line them up by kind | 1:14:37 | 8375 (4.2 min) | 18 |
| 22 | Order 12 at the way out: build a tower: the two white towels below, the mint socks side by side on top | 1:18:48 | 3634 (1.8 min) | 13 |
| 23 | Before the evening guests: paper and cup from the third table, then the two papers by the entrance into the big bin | 1:20:37 | 10179 (5.1 min) | 13 |
| 24 | Order 5: set the four matched socks on end like soldiers so that the customer sees every colour | 1:25:42 | 2004 (1.0 min) | 2 |
| 25 | The laundry in dryers 2 and 3 is hot: open both doors and let them air | 1:26:42 | 1880 (0.9 min) | 4 |
| 26 | Lost property: match six socks by colour, one of each pair in each hand, and pack them pair by pair into the pail on the west table | 1:27:39 | 4946 (2.5 min) | 18 |
| 27 | Clear the drinks away into the trolley and park it at the end of the window for the night | 1:30:07 | 7257 (3.6 min) | 20 |
| 28 | Make the far table free for a big family wash: the single socks to the front table, then wipe it | 1:33:45 | 12765 (6.4 min) | 18 |
| 29 | Order 7: take the top layer off the tower and set the two towels on end beside it | 1:40:08 | 4549 (2.3 min) | 7 |
| 30 | Warm up dryer 5 for the evening guests: look inside, shut it, start it | 1:42:24 | 3799 (1.9 min) | 6 |
| 31 | Order 6: the red pair is paid: pack it into the pail at the window | 1:44:18 | 2396 (1.2 min) | 6 |
| 32 | Shelf for tomorrow: fetch the soap cartons from the customer tables and set them up on end on the wiped far table | 1:45:30 | 6438 (3.2 min) | 12 |
| 33 | Order 3: bring the four face cloths from two window tables together on the first window table | 1:48:43 | 4745 (2.4 min) | 12 |
| 34 | Lay a face cloth ready at each of two places of the south hall | 1:51:06 | 6365 (3.2 min) | 7 |
| 35 | South hall: move the three soap bottles to the third long table for the big order | 1:54:17 | 3325 (1.7 min) | 10 |
| 36 | Order 10: the mint pair goes into the pail of matched socks on the second long table | 1:55:56 | 3682 (1.8 min) | 6 |
| 37 | Order 10: the navy pair waits at the way out: carry it to the last long table and set both on end | 1:57:47 | 3883 (1.9 min) | 7 |
| 38 | Lost property goes on show: carry the pail with the found socks from the front table to the window | 1:59:43 | 3859 (1.9 min) | 4 |
| 39 | Deposit cans go back: pack four cans into the empty pail and set it at the window for the driver | 2:01:39 | 4834 (2.4 min) | 15 |
| 40 | Order 12 is taken apart again: the mint socks off the tower into the pail, both white towels on end | 2:04:04 | 6088 (3.0 min) | 8 |
| 41 | Nobody missed the navy socks from the sorting table: they go into the lost property pail at the window | 2:07:07 | 3904 (2.0 min) | 6 |
| 42 | The found pairs go to the window: the red and the charcoal pair, one sock of each on end so that they are seen | 2:09:04 | 7175 (3.6 min) | 13 |
| 43 | The driver does not come: tip the cans into the big bin and put the empty pail back at the window | 2:12:39 | 4499 (2.2 min) | 6 |
| 44 | The second pail is needed at the third table: carry the empty pail over from the corner table | 2:14:54 | 1936 (1.0 min) | 4 |
| 45 | Two cans are left over: collect them and put them into the pail at the third table | 2:15:52 | 1759 (0.9 min) | 6 |
| 46 | Order 3 is asked for: carry the four face cloths two by two from the window to the front table | 2:16:45 | 6509 (3.3 min) | 12 |
| 47 | Closing time at the window: the found socks go colour by colour into the window pail | 2:20:00 | 4645 (2.3 min) | 12 |
| 48 | Soap for the early customers: carry two bottles to the very first long table | 2:22:19 | 4296 (2.1 min) | 6 |
| 49 | South hall: the pail with the sorted socks goes to another long table, where the customers pass | 2:24:28 | 3816 (1.9 min) | 4 |
| 50 | Order 12 is fetched from the main hall: carry the two white towels to the far table and set them on end there | 2:26:23 | 4898 (2.4 min) | 7 |
| 51 | Order 8: carry the light half to the last window table and build a tower: two towels below, the mint sock on top | 2:28:50 | 5301 (2.7 min) | 11 |
| 52 | Dryers 2 and 3 have aired long enough: shut both doors and warm them up for the evening | 2:31:29 | 3459 (1.7 min) | 8 |
| 53 | Order 10: the last pair, navy, goes from the way out into the pail of matched socks | 2:33:13 | 3722 (1.9 min) | 6 |
| 54 | Order 6 is collected at the window: bring both towels and the navy socks over and set the towels on end | 2:35:04 | 7353 (3.7 min) | 13 |
| 55 | Order 8 goes with the trolley: lay the two light towels in it and push it along the window to the door | 2:38:45 | 3331 (1.7 min) | 10 |
| 56 | Order 6: it takes too much room: towels on end on the next window table, navy socks side by side as a pair | 2:40:25 | 3032 (1.5 min) | 9 |
| 57 | Order 6 is collected at the front: carry its two towels over from the window and set them on end | 2:41:56 | 3039 (1.5 min) | 7 |
| 58 | Single socks: wash the ones from the front table together with the mint one in big washer 6 | 2:43:27 | 17445 (8.7 min) | 19 |
| 59 | Order 6: the navy pair joins the red one in the pail at the window | 2:52:10 | 3500 (1.8 min) | 6 |
| 60 | Collect four soap bottles left on the tables and set them up in a row in the middle of the sorting table | 2:53:55 | 4380 (2.2 min) | 13 |
| 61 | Night wash: gather the four used cleaning cloths from the tables all over the shop and wash them in big washer 2 | 2:56:07 | 12026 (6.0 min) | 22 |
| 62 | Order 7 leaves the south hall: carry the four towels to the last window table and build a tower of three, the fourth stays beside it | 3:02:07 | 16499 (8.2 min) | 15 |
| 63 | Order 8: the rinse of big washer 4 is over, the dark half goes in | 3:10:22 | 12759 (6.4 min) | 20 |
| 64 | Third table after the rush: wipe both long sides where the orders lay and leave the cloth there | 3:16:45 | 5035 (2.5 min) | 8 |
| 65 | Order 10 is asked for at the front: bring the red pair from the south hall and match it there | 3:19:16 | 8060 (4.0 min) | 7 |
| 66 | Order 5: wash it, light and dark apart: the light half into big washer 1, the dark half into big washer 3 | 3:23:18 | 17390 (8.7 min) | 42 |
| 67 | Order 8: the dark half is washed: navy socks and two dark towels out of big washer 4, the towels on end on the first corner table | 3:32:00 | 13194 (6.6 min) | 22 |
| 68 | Big washer 4 smells damp after the dark wash: open the door wide and leave it open so that the drum dries | 3:38:36 | 1955 (1.0 min) | 4 |
| 69 | Big washer 4 is dry inside: shut the door and let it run empty once | 3:39:34 | 1026 (0.5 min) | 6 |
| 70 | Order 3: the four face cloths are washed before they are handed out: from the front table into big washer 5 | 3:40:05 | 11690 (5.8 min) | 22 |
| 71 | The single red sock is washed: out of big washer 6 and onto the second corner table; the other socks stay in for the next wash | 3:45:56 | 5915 (3.0 min) | 12 |
| 72 | Order 5: big washer 3 is done: a forgotten face cloth comes out first, then the two dark towels, on end on the third table to cool | 3:48:53 | 17211 (8.6 min) | 22 |
| 73 | Order 12: a coffee stain on both white towels: from the far table into big washer 3 | 3:57:29 | 8300 (4.2 min) | 16 |
| 74 | Two of the four cleaning cloths are clean: out of big washer 2, one to the second corner table and one to the third table; the other two run once more | 4:01:38 | 8604 (4.3 min) | 18 |
| 75 | Order 6 comes back: a spot on its two towels: from the front table into big washer 4 | 4:05:57 | 6101 (3.1 min) | 16 |
| 76 | Order 5: the light wash is through: out of big washer 1 and in a row on the sorting table | 4:09:00 | 9812 (4.9 min) | 22 |
| 77 | Order 7: juice was spilled over the two grey towels: from the window back into big washer 1 | 4:13:54 | 6424 (3.2 min) | 16 |
| 78 | Order 10 looks for a third red sock: carry the red pair from the front table beside the washed one, three in line | 4:17:07 | 3801 (1.9 min) | 7 |
| 79 | Two clean face cloths for the window seats: one onto the first and one onto the middle window table | 4:19:01 | 3650 (1.8 min) | 8 |
| 80 | The navy socks join the left over socks in big washer 6 and the machine is started | 4:20:50 | 5863 (2.9 min) | 14 |
| 81 | Order 5 is folded: set its two light towels on end in the middle of the sorting table for the customer | 4:23:46 | 3073 (1.5 min) | 7 |
| 82 | The customer of order 5 is at the door: light towels and mint socks to the front table, towels on end, socks as a pair | 4:25:18 | 5234 (2.6 min) | 14 |
| 83 | Order 8: the dark towels are dry too: lay them in the trolley with the light ones | 4:27:55 | 3155 (1.6 min) | 6 |
| 84 | Order 7: the juice is out: both grey towels from big washer 1 to the third table, on end | 4:29:30 | 13010 (6.5 min) | 18 |
| 85 | End of the shift: collect the cleaning cloths from the third table and lay them together on the sorting table for the morning | 4:36:00 | 6420 (3.2 min) | 8 |
| 86 | The day is over: the two dirty cleaning cloths from the sorting table go into big washer 1 | 4:39:13 | 7033 (3.5 min) | 18 |
| 87 | Order 12: the first white towel is clean: out of big washer 3 and onto the third table; the other one goes round once more | 4:42:44 | 7308 (3.7 min) | 14 |
| 88 | Order 7 is whole again: the sand towels come from the window and all four become one tower on the third table | 4:46:23 | 5682 (2.8 min) | 7 |
| 89 | The trolley with order 8 is rolled on along the window, out of the way of the last window table | 4:49:14 | 1429 (0.7 min) | 4 |
| 90 | Order 6: the white towel is clean: out of big washer 4 and onto the first corner table; the blue one stays in for a second wash | 4:49:56 | 6606 (3.3 min) | 12 |
| 91 | Dark colours together: the three red socks of order 10 join the blue towel in big washer 4 and the machine is started | 4:53:15 | 9126 (4.6 min) | 20 |
| 92 | Order 12: the clean white towel is still damp: from the third table into dryer 5 and start it | 4:57:48 | 7008 (3.5 min) | 10 |
| 93 | A cleaning cloth is needed again: one comes out of big washer 1 and onto the second corner table, the other one stays in | 5:01:19 | 5501 (2.8 min) | 12 |
