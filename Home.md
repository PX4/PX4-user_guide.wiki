Welcome to the px4_user_guide wiki!

> **Note** Use the wiki for topics that are not relevant to the users of the library or to normal contributors. 

## Cutting a new version

When we release a new version of PX4, you should generate a corresponding version of the user guide and dev guide. 
These are hosted as below, and branches are automatically updated with changes to the main repo:
- User guide at https://github.com/PX4/docs.px4.io 
- Devguide at https://github.com/PX4/dev.px4.io

To create a new version:
- Create a branch off master named `v1.X.Y` in the respective repos [px4_user_guide](https://github.com/PX4/px4_user_guide) and [Devguide](https://github.com/PX4/Devguide)
  - The "v" prefix is important - it is used as a filter for updates by Jenkins.
- Update the [book.json](https://github.com/PX4/px4_user_guide/blob/master/book.json) in the root for the new branch to change the variable `px4_version` to match the branch name.
  ```
    "variables": {
        "logo": "./assets/site/logo_pro_small.png",
        "px4_version": "v1.X.Y"
    },
   ```
  > **Note** This version updates the title for the front page, and also *may* make any links to examples etc go to the right branch.
- All changes to branches are automatically updated except for the "root" branch at the home URL. We manually need to update this for User guide at https://github.com/PX4/docs.px4.io and Devguide at https://github.com/PX4/dev.px4.io
  - Wait until new branch has appeared in the repo.
  - Delete the root folders docs except those for branches and master (e.g. v1.8.2 etc and master get to stay, but /en, /assets, etc go.
  - Copy the content of the new v1.X.Y branch into the root.
  - Open the `en/index.html` in root, and prefix `stable - ` text to the version in the heading.
  - Upload changes.
- Update book.json in **master** branch to fix the version switcher (this is fetched by all old builds, so you only need to update in master). YOu will need to include the new branch and update text for the stable branch as shown below.
    ```
    "versions": {
            "gitbookConfigURL": "https://raw.githubusercontent.com/PX4/px4_user_guide/master/book.json",
            "options": [
                {
                    "value": "https://docs.px4.io/en/",
                    "text": "stable (v1.X.Y)"  # UPDATE TEXT TO NEW BRANCH NAME HERE
                },
                {
                    "value": "https://docs.px4.io/master/en/",
                    "text": "master"
                },
                { # ADD NEW SECTION FOR THE NEW BRANCH
                    "value": "https://docs.px4.io/v1.X.Y/en/",
                    "text": "v1.X.Y"
                },
                {
                    "value": "https://docs.px4.io/v1.8.2/en/",
                    "text": "v1.8.2"
                }
            ]
        }
  ```

## Versions stop updating

version and "master" branches automatically update when there are changes to content. This is controlled by Jenkins, based on a file in the root of devguide and userguide: https://github.com/PX4/px4_user_guide/blob/master/Jenkinsfile

If updates don't happen in master this is usually a sign that Jenkins has a problem (@dagar to advise). If updates don't happen in a version is it is also possible that something changed in the configuration of master, but not the old branch. In this case you can copy the jenkinsfile from master into the old branch.

> **Note** Updates to old branches are something we try to avoid, but you can if you need to!
