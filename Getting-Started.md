# Frontend Setup
1. Double click SteadFit.xcodeproj in the root folder to open the Xcode project. 
2. Select the SteadFit project (should be the topmost item) in the sidebar. A new pane should pop up–within that, select the section that says Signing & Capabilities. You will need to select a team to use when building and running the app. 
3. You will also need to select a device to run the project, it can either be a simulator or an actual device. To run the app on an actual device, please connect it to your computer via a cable. 
4. To run the project, click the run button on the top left of the screen. The first run will take around 1-2 minutes, subsequent runs will build and run faster. 

## Front End Dependencies
- Apple HealthKit API:
1. Make sure you have HealthKit capabilities under your project target Signing & Capabilities section
2. Make sure you give permission for health data in your info.plist
- Firebase Authentication (FirebaseAuth):
1. Create your own Firebase instance for iOS using this guide: https://firebase.google.com/docs/ios/setup

# Backend Setup

## Steps
1. Clone this repository to the machine that you wish to run the server on.
2. Open a new terminal and navigate to the backend directory (`cd SteadyFit/backend`)
3. Initialize a virtual environment (`python3 -m venv env`)
4. Activate the virtual environment (`source env/bin/activate`)
5. Install the dependencies (`pip install -r requirements.txt`)
6. Set up the server as described in the [Chatter lab](https://eecs441.eecs.umich.edu/asns/chatter-backend)

## Third Party Dependencies
- django
- geopy