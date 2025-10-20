# Welcome to the TSAT Utilities Kit Wiki!

## Overview

Welcome to the official wiki for the **TSAT Utilities Kit (TUK)**! This project is aimed at streamlining some common operations across subsystems. Here, you’ll find comprehensive documentation to help you get started with the kit and understand its features.

> 🚧 This wiki is a Work in Progress. Some info will be missing. I will be updating intermittingly when I have time.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Installation](#installation)
3. [Updating](#updating)
4. [Usage](#usage)
5. [Features](#features)
6. [Support](#support)

## Getting Started

To get started with TUK, you can follow these simple steps:

1. [Installation](#installation)
2. [Usage](#usage)
3. [Features](#features)

## Installation

### Prerequisites

All you need is any old STM32 project!

### Steps

1. In STM32CubeIDE, add a **source** folder named "External" to your project root.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/22673f53-9c71-4244-8fb4-8057aa872541" />

<img width="600" alt="Screenshot 2025-07-12 163133" src="https://github.com/user-attachments/assets/14d255c4-e8b0-4ae7-a8fe-30e6081cb764" />

2. Then open your terminal, and navigate to your project folder in your terminal:
    ```bash
    cd your/project/path
    ```
3. Add this repository as a submodule into your project with:
    ```bash
    git submodule add https://github.com/UMSATS/tsat-utilities-kit External/tsat-utilities-kit
    ```
4. From STM32CubeIDE, right click on the `tsat-utilities-kit/Inc` folder and select `Add/remove include path...`.

> Hint: If you can't open the folder, you may need to refresh your workspace. To do that, right click and hit "Refresh" over the project root.

![image](https://github.com/user-attachments/assets/e30eb95c-88f2-43eb-98f5-ff0784856af0)

5. Leave all configurations selected and hit `OK`.

![image](https://github.com/user-attachments/assets/59422c0e-13c1-4a5c-b44b-ca127c7d8a01)

6. Next, follow the [CAN Wrapper Installation Guide](https://github.com/UMSATS/tsat-utilities-kit/wiki/CAN-Wrapper-Module-Installation-Guide) to enable CAN as required by the CAN Wrapper Module.

7. Next, you will need to define a compiler symbol so TUK can distinguish the family of microprocessor being used. For most UMSATS projects, this will be the L4 family. With the project open and selected, find the navbar and go to `Project > Properties`. Then follow the directions shown in the image below:

<img width="891" height="640" alt="Screenshot 2025-07-12 165149" src="https://github.com/user-attachments/assets/bd7425c1-3c95-46f3-90f5-4c85da1273e3" />

You will get a pop-up that asks if you want to rebuild the index. Hit "Rebuild Index".

7. Go back to your terminal and commit the changes. Note this will also commit any other changes you've made to the project. Consider committing existing changes in a separate commit.
    ```bash
    git add -A
    git commit -m "Install TSAT Utilities Kit"
    ```
8. Push to the remote repository to sync GitHub with your local repository.
    ```bash
    git push origin main
    ```

## Updating

The following steps will update your copy of TUK to the most recent commit:
1. Ensure your project repository is up-to-date and clean (`git pull` to update, then `git status` to check if it's clean. commit and push if it's not).
2. `cd` into the root folder of the submodule.
3. Enter `git pull`.
4. `cd` back to the root folder of your project.
5. Enter:
```bash
git add -A
git commit -m "Update TSAT Utilities Kit"
git push
```

If you have multiple submodules in your project, you can update all of them at once by replacing steps 2-4 with:
```bash
git submodule foreach git pull origin main
```

## Usage

Now you can include the kit in your code by using `#include "tuk/tuk.h"`, or by including individual modules separately via a `tuk/XXXX.h` path.

Note that most modules require initialisation before use. Refer to the module's usage guide for more info.

Here's some example code using the CAN Wrapper Module:

```c
#include "tuk/can_wrapper.h"
#include <stdbool.h>

bool Report_PCB_Temp()
{
	uint16_t temp;
	bool success = TMP235_Read_Temp(&temp);
	if (success)
	{
		uint8_t my_data[CAN_MAX_BODY_SIZE] = {0};
		SET_MSG_DATA(my_data, 0, uint8_t, TEL_PCB_TEMP);
		SET_MSG_DATA(my_data, 1, uint16_t, temp);
		CANWrapper_Transmit(&hcan1, NODE_CDH, CMD_CDH_PROCESS_TELEMETRY_REPORT, my_data);
	}

	return success;
}
```

Each module has its own usage guide below:

- [CAN Wrapper Module Usage Guide](https://github.com/UMSATS/tsat-utilities-kit/wiki/CAN-Wrapper-Module-Usage-Guide)
- [Debug Module Usage Guide](https://github.com/UMSATS/tsat-utilities-kit/wiki/Debug-Module-Usage-Guide)

## Features

- **CAN Wrapper Module**: This module wraps a simpler interface around HAL's CAN interface for sending & receiving messages onboard the TSAT satellite.
- **Debug Module**: Contains debugging utilities, such as print macros and a logger for storing diagnostic data.

More things are coming soon!

 - **Update Installer**
 - **assert.h** for the Debug Module
 - **Flash Module**

## Support

If you encounter any issues or have any questions, contact me at logan.furedi@umsats.ca. If you find a bug, feel free to open an [issue](https://github.com/UMSATS/tsat-utilities-kit/issues) on GitHub.