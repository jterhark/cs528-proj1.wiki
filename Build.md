# Build

## Source
In this [repo](https://github.com/jterhark/cs528-proj1). To view, download and unzip the project. Any assets that I have added to the scene will be in ``Assets/UIC/jterha2``. Scripts are in the ``./Scripts`` folder.

A zip of the entire project (~5GB) is available [here](https://drive.google.com/file/d/1LKxnSrz8qrzS9dKTsEA4HAxRDBg8XuSn/view?usp=sharing) to avoid git LFS if needed.

A zip of the Vive build (~0.6GB) is available [here](https://drive.google.com/file/d/17X8oPm3cXqx2Oo4NoyPSfiXmqhfK8wwC/view?usp=sharing)

## Vive

### Running
Download the Vive build from this repository and run it. If in the Continuum classroom, a copy of the build can be found at ``C:\Users\VRAR\Desktop\jterha2\Build``.

### Building
In order to run this application on the Vive, Steam VR and Unity 2019.2.11f1 must be installed. To build,
 - Download the application from this repo and unzip it.
 - Open ``/Assets/UIC/UIC SEO Grove`` and run in Unity to make sure there are no errors (there shouldn't be).
 - Go to ``File->Build Settings`` and make sure ``UIC/UIC SEO Grove`` appears in the list. If not, click ``Add Open Scenes``.
 - Click ``Build`` or ``Build and Run`` depending on your goal.
 - Specify your output directory
 - Run the ``.exe``
 
## CAVE2
### Running
In the GetReal3D control panel, sync the ``Chicago-jterhark`` application and run when ready. This part of the application cannot be run outside of the CAVE2 environment.

### Building
For the most up to date instructions, follow the steps provided by UIC EVL [here](https://github.com/uic-evl/omicron-unity/wiki/Guide-for-running-Unity-in-CAVE2#building-on-cave2).