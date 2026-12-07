# Real Profile backend checks

These opt-in checks run on a dedicated debug Termux device with Android 8/API 26
or newer. They use production `ProfileSessionHelper` commands under the app UID
with real Termux, OpenSSH, and Ubuntu Proot processes. The 18 cases cover the
backend commands and termination behavior. UI and PTY lifecycle checks are
separate. The cases do not save real presets.

## Prepare the fixtures

1. Start a disposable OpenSSH test server on the ADB host's loopback interface,
   port 20022. Authorize a test-only SSH key for a test account. Obtain the
   server's public host key directly from the server.
2. Install the debug app on the test device and initialize Termux. Use the same
   signing key as any existing debug installation. Stop on signature mismatch
   and preserve existing app data.
3. In a Termux session, install OpenSSH and Proot Distro. Use an existing
   disposable Ubuntu guest or create one if the name below is unused.

   ```sh
   pkg install openssh proot-distro
   proot-distro install --name profile-test-ubuntu ubuntu:24.04
   ```

4. Save the test private key as `~/.ssh/profile-test-key`. Add the trusted host
   key for `[127.0.0.1]:20022` to `~/.ssh/profile-test-known-hosts`. Set both
   files to mode 600. Add a new SSH alias to `~/.ssh/config`, keeping existing
   entries. The example assumes a test account named `profile-test`.

   ```sshconfig
   Host profile-test-ssh
       HostName 127.0.0.1
       Port 20022
       User profile-test
       IdentityFile ~/.ssh/profile-test-key
       IdentitiesOnly yes
       BatchMode yes
       StrictHostKeyChecking yes
       UserKnownHostsFile ~/.ssh/profile-test-known-hosts
       RequestTTY force
   ```

## Run the checks

Run from the repository root. Set `ANDROID_SERIAL` to the dedicated device's
serial from `adb devices`. Build the app and instrumentation APK, then install
both without clearing app data.

```sh
./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :app:testDebugUnitTest
abi="$(adb -s "$ANDROID_SERIAL" shell getprop ro.product.cpu.abi | tr -d '\r')"
adb -s "$ANDROID_SERIAL" install -r "app/build/outputs/apk/debug/termux-app_apt-android-7-debug_${abi}.apk"
adb -s "$ANDROID_SERIAL" install -r app/build/outputs/apk/androidTest/debug/app-debug-androidTest.apk
```

Inspect `adb -s "$ANDROID_SERIAL" reverse --list` before adding the mapping.
Reuse an existing match from device port 20022 to host port 20022. If the port
is unused, create the mapping. Leave unrelated mappings in place.

```sh
adb -s "$ANDROID_SERIAL" reverse tcp:20022 tcp:20022
adb -s "$ANDROID_SERIAL" shell am instrument -w \
  -e sshAlias profile-test-ssh -e prootName profile-test-ubuntu \
  com.termux.test/com.termux.app.profiles.ProfileDeviceRunner
```

Success requires `PROFILE_DEVICE_TESTS_PASSED=18` and no
`PROFILE_DEVICE_TESTS_FAILED` marker. Instrumentation restarts the app process.
After the run, remove the ADB mapping only if this run created it. When the
fixtures are no longer needed, remove only the test alias, key, host-key record,
disposable SSH server, and disposable Proot guest.
