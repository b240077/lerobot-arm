# LEROBOT MANUAL

SO-ARM101 robot arms: install file and user manual

![Follower arm and leader arm](cover.jpg)

## Download

| File | What it is |
|---|---|
| **[Download the install file](https://github.com/b240077/lerobot-arm/raw/main/LeRobot_Arm_FINAL.zip)** | `LeRobot_Arm_FINAL.zip`, all programs. Save it in **Downloads** on the laptop and do not unzip it |
| **[Open the user manual (PDF)](https://github.com/b240077/lerobot-arm/blob/main/LeRobot_User_Manual.pdf)** | 10 pages with pictures. **Start here** |
| [User manual (Word)](https://github.com/b240077/lerobot-arm/raw/main/LeRobot_User_Manual.docx) | The same manual, to edit |
| [Short command list (PDF)](https://github.com/b240077/lerobot-arm/blob/main/New_Laptop_Commands.pdf) | The commands and all distances |

On a phone you can read the manuals. The install file is only for a laptop with **Windows 11** (Intel or AMD).

## What the arm can do

| Phase | What happens |
|---|---|
| 1. Copy | You move the leader arm, the follower copies it |
| 2. Repeat | The follower repeats a recorded pick and place |
| 3. Colours | You type red, green or blue, the camera finds the cube and the arm sorts it |
| 4. Drive | You steer with the keyboard, a game controller or a phone |
| 5. LeLab | The official LeRobot window with buttons |

Phases 1 to 3 are tested on the arms. Phase 4 is tested only in practice mode, and Phase 5 not yet on the arms.

## Only for this pair of arms

The programs contain the calibration and the recorded movements of **one pair of arms** and look for exactly these two. They do not run on another SO-ARM101.

## Safety

Read part 2 of the manual before you switch on the 12V. In an emergency switch off the follower's 12V; the arm then drops at once.

## Credits

Not an official project of Hiwonder or Hugging Face. The installer downloads [LeRobot](https://github.com/huggingface/lerobot) (Apache-2.0). The photos and the 3D model in the manuals come from [SO-ARM100 by TheRobotStudio](https://github.com/TheRobotStudio/SO-ARM100) (Apache-2.0, cropped, coloured, posed and labelled, see `SO-ARM100_LICENSE.txt`). The install file contains [LeLab](https://github.com/huggingface/leLab) (Apache-2.0, licence inside).
