---
title: "Haml and GitHub Flow"
pubDatetime: 2013-06-30T00:00:00+08:00
description: "Quick notes on Haml template links, the core principles of GitHub Flow, and classic Git learning resources."
tags:
  - "Haml"
  - "Github"
  - "Workflow"
  - "Tech"
---

**Haml** [http://haml.info](http://haml.info/)

**Haml to Html** [http://www.htmltohaml.com/](http://www.htmltohaml.com/)

### GitHub Flow [http://scottchacon.com/2011/08/31/github-flow.html](http://scottchacon.com/2011/08/31/github-flow.html)

- Anything in the `master` branch is deployable
- To work on something new, create a descriptively named branch off of `master` (ie: `new-oauth2-scopes`)
- Commit to that branch locally and regularly push your work to the same named branch on the server
- When you need feedback or help, or you think the branch is ready for merging, open a [pull request](http://help.github.com/send-pull-requests/)
- After someone else has reviewed and signed off on the feature, you can merge it into master
- Once it is merged and pushed to ‘master’, you can and *should* deploy immediately

### Three Git resources
- One of the best git introduction videos that talks about "what's behind the scenes": 
[http://blip.tv/open-source-developers-conference/git-for-ages-4-and-up-4460524](http://blip.tv/open-source-developers-conference/git-for-ages-4-and-up-4460524)

- One of our students wrote down the details of how to do the Github Flow process: 
[http://adeluccar.herokuapp.com/blog/2013/05/10/adeluccars-guide-to-easy-github-flow-for-students/](http://adeluccar.herokuapp.com/blog/2013/05/10/adeluccars-guide-to-easy-github-flow-for-students/)

- Lastly, the video Kevin made that talks about an alternative git flow (not the Github Flow process that we use in this course). 
[http://blog.hashrocket.com/posts/feature-development-with-git-branching](http://blog.hashrocket.com/posts/feature-development-with-git-branching)
