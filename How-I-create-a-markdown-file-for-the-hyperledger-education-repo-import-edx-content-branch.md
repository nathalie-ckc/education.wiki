<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Note](#note)
- [Environment](#environment)
- [Workflow](#workflow)
- [Markdown stuff](#markdown-stuff)

<!-- /TOC -->

# Note

This is not a supported document.  Just some quick notes I made in case it helps, and more for my reference.

# Environment

VirtualBox VM with Ubuntu: https://www.lifewire.com/install-ubuntu-linux-windows-10-steps-2202108

I believe I had to apt-get the packages for git, vim and the Atom editor

For the Atom editor, I got the packages markdown-preview-enhanced and markdown-toc

# Workflow

I make sure I have assigned the issue to myself in the hyperledger github, so no one is duplicating work.

Mostly follow: https://tkuhrt.github.io/git-workflow/

I prefer vim, so I set that up as my default editor for git.

At the point where I create a branch for my work in my fork, I call it something like edx-issue##-mine. E.g. if I'm addressing issue #48, I'd call it edx-issue48-mine.  I make all the little commits that I please (git add <files>, git commit -s -m "commit message") & push them to my fork. (git push origin edx-issue48-mine)

When my branch is all done & I'm ready to submit it, I squash everything on a clean branch:
* git checkout edx-issue48-mine
* git checkout -b edx-issue48
* git fetch upstream
  * Then I do "pick" for the first commit and "squash" for all the rest, :wq
  * Then in the squashed commit message, I give a nice clean summary and make sure my sign-off is in. Note that the first line's first N characters become the title (vim highlights that portion in yellow), so give it a nice title before diving into the details.
* git push origin edx-issue48

Then I compare in github against the hyperledger import-edx-content branch & make the pull request using my edx-issue48 branch.

# Markdown stuff

I model everything I do after what Tracy already put in https://github.com/hyperledger/education/blob/import-edx-content/LFS171x/docs/the-promise-of-business-blockchain-technologies.md

To get the URL for the video, just right click on the YouTube video and YouTube gives you a menue with the option to copy the URL.

Once I'm done populating all the content, I verify that it matches what's in the course by going through what I've pushed to my fork, on the github site itself.  Then I toggle the Atom package markdown-toc and it pops in an auto-generated table of contents for me & I make sure that it went in the right place.  The TOC is set to update on save.  If markdown-toc doesn't create a TOC, I've found closing atom & re-opening the file & trying again to work.