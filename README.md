# ReactNativeChatApp
A Simple Chat application that utilises WebSocket Polyfill in React-native. 

- Client and Server both have separate dependencies.
- Run 'npm i' on the server folder, then execute the server by node index.js
- Run 'npm i' on the root folder, then run the porject the same way you run any react-native app  [ios/chatter.xcodeproj]
## Running the demo

1. Start the WebSocket server:

   ```bash
   cd server
   npm i
   node index.js
   ```

2. Install and start the React Native client:

   ```bash
   npm i
   npm start
   ```

3. Open `ios/chatter.xcodeproj` in Xcode, select the `chatter` scheme, and run it in an iOS simulator.

   Facebook login requires the Facebook SDK at `Documents/FacebookSDK`; see [antigirl/ios-starterpack](https://github.com/antigirl/ios-starterpack).

- Requires facebook SDK for the facebook login to work, it needs to be located in Documents/FacebookSDK [see here](https://github.com/antigirl/ios-starterpack)

![](https://raw.githubusercontent.com/antigirl/ReactNativeChatApp/master/screenshot.png)
