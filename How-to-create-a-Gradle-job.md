## Job creation
1. To access the "new item" page, copy-paste this URL `https://ci.codemc.io/view/Author/job/YOUR_USERNAME_HERE/newJob` and replace _YOUR_USERNAME_HERE_ with your Jenkins username.
2. Enter the job name in the top text box, and select "Freestyle project". Click the "OK" button at the bottom of the page.
3. Your job is now created! You should be redirected to the configuration page. Now, let's see the most common and useful options.

## Job configuration
### SCM
* In the "Source Code Management" (SCM) section, click on the "git" radio button.
* Click on "Add repository", and paste your repository URL.
* If you want to build a specific branch, put its name in the "Branch Specifier" field.

### Build Triggers (optional)
* Click on the "Poll SCM" radio button.
* Insert "*/5 * * * *" in the field. That way, the CI will check your project every 5 minutes for commits and start a build if the result is positive.

### Build Environment (optional)
* It is recommended to enable the following option: "Add timestamps to the Console Output"

### Build
* Click on "Add build step"
* Select "Invoke Gradle script"
* Click on the "Use Gradle Wrapper" radio button.
* Click on "Make gradlew executable".
* Inser your tasks in the "Tasks" field, by default use "clean build"

### Post-build Actions
* Add this post-build action: "Archive the artifacts".
* In "Files to archive", specify the artifact folder. By default it's "*/build/libs/<name of your plugin>.jar". But if you setup a gradle task to use the target folder, it's simply "target/*".

## Finishing
1. Click on the "Save" button. All changes will be applied, and you will be redirected to your job page.
2. To launch the first build, click on "Build" in the sidebar: a new item will appear in "Build history".
3. If you want to see the live console, click on the rotating icon next to the build number.