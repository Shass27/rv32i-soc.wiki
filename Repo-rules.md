# Some Basic Rules
Here I'm just gonna lay down some minimal rules to keep in mind while developing this project
## Maintaining the main branch
- Everyone should have their own branch, where they would be working on the some specific part. the branch name should explain that a bit and the contributor name eg: - `alu_shas` (don't mind the example.. idk what else to come up with lol). 
- After good enough testing in your branch one should open a pull request and discuss with the author of the last commit to the main branch or the last person who opened a pull request that was successfully closed and get it done with. Incase if you are unsure you can call the whole team to discuss it out nw! 
- In every pull request, don't forget to have a short description of what is begin added to the project as that could be helpful in many ways.
### Merge Strategy
Avoid Rebase Merge for now because of complications try using regular merge if the commit history is clean (such that no minor messages like bug fixes or something is included) and required to be present in the main branch. If the commit history of your branch is not that significant then use Squash Merge which is highly recommended because you don't need to be under pressure of working formally in your own branch with proper commit history and helps you focus on the engineering.
### Commit message style
I mean you guys should know this... make it academically, technically sound and not too elaborate or not too short. Don't write the message from GPT because that becomes very visible and wont look good in the commit history and we don't want that.
## Handling releases
Since this is a big project we don't want this to stop sharing this project or adding it in ur resumes. So we are gonna maintain releases 
and maintain tags in the format of v x.y.z... x for main releases, y for smaller releases and z (which we may try to avoid) for minor and necessary releases. Whenever someone feels like a release is needed we can discuss and proceed. we shall try to focus on the x part as much as possible as it will be easier to maintain a README. And the most stable and final release can be shared with people and can be added in your resume. 
## README
Under every major release an thorough update in readme is required where everyone should contribute in maintaining it.