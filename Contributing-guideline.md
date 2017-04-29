# Pick an issue
You can find open issues on the issues section of this repo.<br/>
There are different tags which are pretty self explanatory; If you are just starting out you could check out ` starter-issue`, if you are total beginner in programming you can check issue with tag `beginner-friendly`.<br/>
If you are not a programmer or you just enjoy very much writing or editing content, we got some issues for you too, check `content` issues.<br/>
Our website need a lot of design love, so if you are designer and don't know anything (and don't want to know anything :) ) abut coding, we got some stuff for you too, check `style`. <br/>
Please keep in mind that those tags are just a way to help you to figured out which issues you want to work on faster, they are not limiting and everybody is encourage to work on whatever want and to give feedbacks on any issues.

If any of the open issues are of your taste, you can always propose something to work on.<br/>
Open an issue where you explain what you would like to work and how are you thiking to implement it.<br/>
Please tag `@gsambrotta` on it.

# Clone, Pull and Push
You don't have to create a fork if you don't want to, but is very imporant you create your own branch.
We don't accept push to the master directly.<br/>
Be sure to have the last version when you start working on a new branch:
```
git checkout master
git pull origin master
git checkout -b 00_my_branch_name

```
Please write a meaningful name for your branch, ideally you want to put the number of the issue you are working on and a short title which recall the issue name:<br/>
i.e. 

```
26_twitter_widget_city
```

Once you are done with your changes, commit and push.
```
git rebase origin/master
git push origin 00_my_branch_name
```

# Pull Request
After you push your branch, you want to create a Pull Request. <br/>
Create a PR to master branch, write a meaningful title.
In the PR description add a link to your issue, a description of what you have done and if you have addictional materials (screenshots, links, ..) that can help rewiers to understand better what you have work on, be sure to include them as well.
Feel free to tag someone for the review, if you have someone in mind.

If nobody reviews your PR after 3 days, tag `@gsambrotta` in the comments.

# Merge into master
Your PR will be rewied by someone from the community. <br/>
You will be asked to make some changes or maybe not. <br/>
Generally, you need to have two +1 from the community in order to have your PR merged.<br/>

# Check out your work online
Once your PR is merged into master you could check your amazing work at: http://website-relaunch.opentechschool.org/ <br/>
Thank you!!