For those who have built and run Android projects in the past, setting up the Branham Player for Android is a very familiar and straightforward process. This document guides a new engineer through the steps to build and run the project.

# Obtain the Source Files

This project uses [Git](https://git-scm.com) as its source control tool of choice. Please install this tool on the development machine before continuing.

1. Clone the project from the repository:

    ```bash
    git clone git@gitlab.com:branham-player/android.git
    ```

1. Open the project's root folder in [Android Studio](https://developer.android.com/studio/) 3.3 or above. As of the time of this writing, 3.3 is not yet generally available and is accessible from the [preview page](https://developer.android.com/studio/preview/).

# Configure Gradle

Secrets, such as API keys, are not checked into GitLab and must be configured separately. These steps show how to set up the build to utilize these secret values.

1. Create a `gradle.properties` file at one of the following locations, creating the parent folders, as needed:

    * **Windows:** `C:\Users\<Your Username>\.gradle`
    * **Mac or Linux:** `~/.gradle`

1. Open the Gradle file in a text editor, and add the following line:

    ```text
    BRANHAM_PLAYER_ANDROID_DEV_LOGGLY_KEY="<API Key>"
    ```

1. Replace the "API Key" with a real key found by logging into the [Loggly account](https://spryn.loggly.com/) > Source Setup > Customer Tokens

1. Build the project in Android Studio

# Configure Firebase

This application uses [Google Firebase](https://firebase.com/), but the configuration files are not pushed up to the repository for security purposes.

1. Go to the Branham Player project in the [Firebase Console](https://console.firebase.google.com/) > Project Settings > General

1. Download the `google-services.json` file

1. Place the file into the `base/` folder and the `installed/` folder. These are two identical copies of the same JSON file.
