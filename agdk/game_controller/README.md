# Game Controller library sample

This is a basic sample app that demonstrates use of the Game Controller
library. The sample:

* Displays graphical representation of control inputs from the active controller
* Displays information about connected controllers
* Provides an interface to test optional extended controller features,
such as vibration
* Displays integrated motion sensor data from the device if available
* Displays hardware keyboard connection status

## Prerequisites

Before building in Android Studio 2026.1.1 Patch 1 (Quail 1) or higher the following prerequisites
must be performed:

### ImGui

1. Open a terminal and set the working directory to `agdk/third_party/`
2. `git clone https://github.com/ocornut/imgui`

## Building

Open the `game_controller` directory in Android Studio 2026.1.1 Patch 1 (Quail 1) or higher. You can
then build and run the samples from Android Studio.

## Version history

1.1.5 - Updated to current AGDK versions
1.1.4 - Updated to current AGDK/NDK/AGP versions, 16KB page compatible fix

## License

Copyright 2021 The Android Open Source Project

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
