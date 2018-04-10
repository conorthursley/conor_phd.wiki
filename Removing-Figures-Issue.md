Over the last two weeks, I had been generating matlab figures in the Git folder on my desktop computer and saving the figures and the new code to my local repo. When pushing that local repo to the origin on GitHub, it failed. I ignored it for 2 weeks until realising none of my new code had been up on Github for two weeks. I investigated the issue and found that the figures generated were extremely large in comparison to the Matlab scripts and was causing memory issues for the Git push.

I implemented a gitignore file that will ignore all file extensions with the .fig extension. 

To work around the figures issue, I created a new branch from the last commit that did not include any figures. I then took that branch and moved all of the updated code to that branch (minus the figures) and committed that to my local repo and then pushed to the github server. 

I think it has all been fixed. 

Conor

10/04/2018
