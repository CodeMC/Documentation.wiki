## Job creation
1. To access the "new item" page, copy-paste this URL `https://ci.codemc.io/view/Author/job/YOUR_USERNAME_HERE/newJob` and replace _YOUR_USERNAME_HERE_ with your Jenkins username.
2. Enter the job name in the top text box, and select "Maven project". Click the "OK" button at the bottom of the page.
3. Your job is now created! You should be redirected to the configuration page. Now, let's see the most common and useful options.

## Job configuration
### SCM
* In the "Source Code Management" (SCM) section, click on the "git" radio button.
* Click on "Add repository", and paste your repository URL.
* If you want to build a specific branch, put its name in the "Branch Specifier" field.

### Build Environment
* It is recommended to enable the following option: "Add timestamps to the Console Output"

### Build
* Write the path to your parent _pom.xml_ in "Root POM".
* In the "Goals and options" field, set your default maven goals. If you want to deploy the artifacts to the CodeMC maven repository, see the last item of the [FAQ wiki page](https://github.com/CodeMC/CI-Documentation/wiki#faq) "How do I deploy my build Maven artifact to the repository?".

### Post-build Actions
* Add this post-build action: "Archive the artifacts".
* In "Files to archive", put this: `target/*.jar` (default destination of the jar files) or `**/target/*.jar` if it is a multi-modules project.
* Click on the "Advanced" button and set `**/target/original-*.jar` in the "Exclusions" field.

## Finishing
1. Click on the "Save" button. All changes will be applied, and you will be redirected to your job page.
2. To launch the first build, click on "Build" in the sidebar: a new item will appear in "Build history".
3. If you want to see the live console, click on the rotating icon next to the build number.