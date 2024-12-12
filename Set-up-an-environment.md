# Project Requirement

- AGP: `8.7.2` or later
- Gradle: `8.9` or later
- Java JDK - `17` or later


## Install the necessary tools

We recommend installing the latest stable versions for compatibility and better performance. or install the [Jetbrains Toolbox](https://www.jetbrains.com/toolbox-app/) app to download and install all IDE.

<table>
   <tr>
      <td>Tool</td>
      <td>Comments</td>
   </tr>
    <tr>
        <td><a href="https://developer.android.com/studio">Android Studio</a></td>
        <td>You will use Android Studio to open our multiplatform applications and run them on simulated or hardware devices.</td>
    </tr>
    <tr>
        <td>
          <p><a href="https://apps.apple.com/us/app/xcode/id497799835">Xcode</a></p>
          <p>Xcode is required if you want to run iOS applications on a simulated or real device. If you use a different operating system, skip this tool.</p>
        </td>
        <td>
          <p>Launch Xcode in a separate window to accept its license terms and allow it to perform some necessary initial tasks.</p>
          <p>Most of the time, Xcode will work in the background. You will use it to add Swift or Objective-C code to your iOS application.</p>
            <note>
              <p>
                We generally recommend using the latest stable versions for all tools. However, Kotlin/Native sometimes doesn't support the newest Xcode right away. You can check supported versions in the <a href="https://kotlinlang.org/docs/multiplatform-compatibility-guide.html#version-compatibility">compatibility guide</a>, and if necessary, <a href="https://developer.apple.com/download/all/?q=Xcode">install an earlier version of Xcode</a>.
              </p>
            </note>   
      </td>
   </tr>
   <tr>
        <td><a href="https://www.oracle.com/java/technologies/javase-downloads.html">JDK</a></td>
        <td>To check whether Java is installed, run the following command in the Android Studio terminal or your command line: <code style="block"
            lang="bash">java -version</code> and make sure you've installed Java JDK 17 version</td>
   </tr>
   <tr>
        <td><a href="https://kotlinlang.org/docs/multiplatform-plugin-releases.html">Kotlin Multiplatform plugin</a></td>
        <td><p>In Android Studio, open <strong>Settings</strong> (<strong>Preferences</strong>) and find the <strong>Plugins</strong> page. Search the <strong>Marketplace</strong> tab for <i>Kotlin Multiplatform</i>, and then install it.</p>
<note>
              <p>
                The KMP plugin doesn't support <a href="https://kotlinlang.org/docs/k2-compiler-migration-guide.html#support-in-ides">K2 mode</a>) yet.
                To use the plugin, disable K2 mode: in your IDE, go to <b>Settings | Languages & Frameworks | Kotlin</b> and uncheck the <b>Enable K2 mode</b> option.
              </p>
            </note>
</td>
   </tr>
   <tr>
        <td><a href="https://kotlinlang.org/docs/releases.html#update-to-a-new-release">Kotlin plugin</a></td>
        <td>
            <p>The Kotlin plugin is bundled and automatically updated with each Android Studio release.</p>
        </td>
   </tr>
   <tr>
        <td><a href="https://git-scm.com/downloads">Git</a></td>
        <td>
            <p>Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.</p>
        </td>
   </tr>
</table>

---

## Install Git
Before using Git in Android Studio, make sure Git is installed on your machine.

Windows: Download Git from Git for Windows and install it.
macOS: Git is usually pre-installed. If not, you can install it via Homebrew (brew install git).
Linux: Install Git through your package manager. For example:
```bash
sudo apt install git  # Debian-based systems
sudo yum install git  # Red Hat-based systems
```
## Configure Git
Once Git is installed, configure it with your user information.
Open a terminal or command prompt and run these commands:

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

## Enable Git in Android Studio
Open Android Studio and go to the Settings or Preferences (on macOS):

Windows/Linux: File > Settings
macOS: Android Studio > Preferences
In the search bar, type Git to find the Git settings.

Under Version Control -> Git, make sure Git is selected. You may need to specify the path to the Git executable if it's not automatically detected (for most installations, Android Studio will find Git).

Click OK to save the settings.

---

## Check your environment

To make sure everything works as expected, install and run the KDoctor tool:

> \[!NOTE]
> KDoctor works on macOS only. If you use a different operating system, skip this step.
>

1. In the Android Studio terminal or your command-line tool, run the following command to install the tool using Homebrew:

    ```bash
    brew install kdoctor
    ```

   If you don't have Homebrew yet, [install it](https://brew.sh/) or see the KDoctor [README](https://github.com/Kotlin/kdoctor#installation) for other 
   ways to install it.
2. After the installation is completed, call KDoctor in the console: 

    ```bash
    kdoctor
    ```

3. If KDoctor diagnoses any problems while checking your environment, review the output for issues and possible solutions:

   * Fix any failed checks (`[x]`). You can find problem descriptions and potential solutions after the `*` symbol.
   * Check the warnings (`[!]`) and successful messages (`[v]`). They may contain useful notes and tips, as well.
  