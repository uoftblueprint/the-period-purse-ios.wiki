<a name="debugger"></a>
# Installing Debugger
1. Install Homebrew
2. run ```brew install --cask react-native-debugger```
3. Run project using ```npm run ios```
4. After simulator launches, go to "Device" > "Shake" to launch debugger
![image](https://user-images.githubusercontent.com/22108651/150660743-7a188d88-300d-4a12-8cfb-ef2712d0e506.png)
5. Launch the react-native debugger (It's a separate application that's not the browser) ![image](https://user-images.githubusercontent.com/63024415/152467946-b8ec8bef-a747-4039-b6f5-92b276ea8003.png)
6. Call ```showAsyncStorageContentInDev()``` in the react-native debugger console to see async storage

## Running Debugger Notes
* You need to close the debugger in your browser so you can use RND (React Native Debugger)
* After switching debuggers and/or turning on/off debug mode, you may need to reload the app (try via metro & via the app) for the debugger to work.
* If you're seeing the error message below, try restarting metro. If that doesn't fix it, then try rebuilding. ![image](https://user-images.githubusercontent.com/63024415/152467585-ce12bd5b-2c37-42a4-8363-1c9e78bbedb3.png)