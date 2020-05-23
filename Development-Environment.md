## Setup and system requirements

TODO: Write the required software, versions, etc. here

### Android Studio
To run the project locally on an Android emulator you will need to have Android Studio installed and running on your system. To ensure your environment is setup properly please follow the instructions found [here](https://reactnative.dev/docs/environment-setup). Carry out the steps under the "React Native CLI Quickstart" tab for your operating system.

Once done navigate to the `mobile-app` folder and run `yarn android`.

### IOS
TODO

***

## Running the back end

You must be in the server directory to run these commands successfully.

### Usage

#### Install dependencies

```
npm install
```

#### Run server

```
npm run start
```

#### Test build

```
npm run test
```

***

## Running the front end

You must be in the mobile-app directory to run these commands successfully.

### Usage

#### Install dependencies

If you are running this app for the first time, make sure you install yarn dependencies

```
yarn install --frozen-lockfile
```

before running Dinr on ios, you will need to install all the Pods. Make sure you have installed [CocoaPods](https://cocoapods.org/#install) before running the commands below

```
cd ios && pod install && cd ..
```

#### Run on iOS (Only available on MacOS. You will need to have XCode installed together with Command Line Tools)

```
yarn ios
```

#### Run on Android

```
yarn android
```
