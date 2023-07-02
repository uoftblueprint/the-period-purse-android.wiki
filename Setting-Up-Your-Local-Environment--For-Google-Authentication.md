This is the current workflow for enabling Google Authentication locally, which will in turn enable other Google services that M. Nation offers, such as Google Drive back-up.

From what we understand so far, Google services uses SHA-256, which is unique to each computer, to ensure that only selected computers can use the enabled Google Cloud APIs. This means that if you created a binding between your computer and the Google APIs, only your computer will be able to use the APIs you enabled on Google Cloud Console. The Google Play Console contains a specific SHA-256 that we use for the release build. This ensures that any M. Nation downloaded from the Google Play Store will be allowed to use the Google APIs served by the official The Period Purse Google Play Console account. For development purposes, because of the lack of an official Blueprint Google Cloud Console account, the procedure is to create your own.

To set up Google Authentication:
1. Create an account for Google Cloud Console
2. Create a new project
<img width="638" alt="Screenshot 2023-06-11 at 3 03 22 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/bfce68fb-0a2e-48ca-9482-4d7e310aac43">
<img width="642" alt="Screenshot 2023-06-11 at 3 04 05 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/027e9b80-8a99-4fdc-81ca-8e22b60f1376">

3. Library, then enable Google Drive API
<img width="763" alt="Screenshot 2023-06-11 at 3 05 46 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/01baf092-dae8-4d9b-9f55-566e6d132e1c">
<img width="763" alt="Screenshot 2023-06-11 at 3 06 36 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/aa8b3d85-024e-4ecb-a373-0d43456763bc">
<img width="1471" alt="Screenshot 2023-06-11 at 3 07 08 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/954fd23c-431e-4bc4-b089-fa8c9747c0dc">

Configure OAuth consent screen:
<img width="1509" alt="Screenshot 2023-07-02 at 4 51 14 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/40429d2f-7888-4ade-af3d-bf0386d38ee4">
In scopes, add the following two
<img width="1509" alt="Screenshot 2023-07-02 at 4 52 38 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/304e39ad-4acc-40d3-b49d-6fca15981dd5">

4. Go over to Firebase and add a new project. The project you created in Google Cloud Console should appear. Select that
5. Continue with "Pay as you go". Any number of requests < 20,000 should not be charged. Complete the rest of the set up

<img width="1471" alt="Screenshot 2023-06-11 at 3 08 08 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/82b73613-5590-4f68-9240-85bc3ab73f0d">
<img width="1471" alt="Screenshot 2023-06-11 at 3 10 59 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/ae9f56cf-23f7-4e25-a659-bd7a37150cc2">

6. In the dashboard in Firebase, select the Android icon and fill in the following information:
7. Continue and complete the set up, don't fill in SHA-1 in this step.
<img width="1471" alt="Screenshot 2023-06-11 at 3 12 38 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/7b4ce400-f8d3-4fc4-8b5a-83b8cbe0bb9b">
<img width="1471" alt="Screenshot 2023-06-11 at 3 13 27 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/96b9886f-de14-4b81-8485-75583d6119ed">

8. Back in the dashboard, click on the settings button
<img width="596" alt="Screenshot 2023-06-11 at 3 17 18 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/fd86363c-99ff-4e18-8fdc-833f24946a8c">
9. In project settings, scroll down and click "Add fingerprint"
<img width="1019" alt="Screenshot 2023-06-11 at 3 17 56 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/975a0ad3-a0ad-4b06-beab-0214e66bb2ee">
10. To obtain your SHA-256, go over to Android Studio and open up the M. Nation project. On the right tab, click on "signing report" and SHA-256 should be printed in the console. Copy the key to Firebase and save.
<img width="1509" alt="Screenshot 2023-06-11 at 3 19 31 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/ba033ebc-fe76-462d-bdb0-d00b10347694">
11. Now download google-services.json and place it inside `tpp/app`. Restart the app, and Google Authentication should work locally.
<img width="963" alt="Screenshot 2023-06-11 at 3 21 14 PM" src="https://github.com/uoftblueprint/the-period-purse-2023/assets/75044178/741511bf-de3e-407f-9621-88586f6711d3">


