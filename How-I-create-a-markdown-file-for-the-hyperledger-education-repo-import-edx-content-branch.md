# Environment

VirtualBox VM with Ubuntu: https://www.lifewire.com/install-ubuntu-linux-windows-10-steps-2202108

I believe I had to apt-get the packages for git, vim and the Atom editor

For the Atom editor, I got the packages markdown-preview-enhanced and markdown-toc

# Workflow

Mostly follow: https://tkuhrt.github.io/git-workflow/

I prefer vim, so I set that up as my default editor for git.

At the point where I create a branch for my work in my fork, I call it something like edx-issue##-mine. E.g. if I'm addressing issue #48, I'd call it edx-issue48-mine.  I make all the little commits that I please (git add <files>, git commit -s -m "commit message") & push them to my fork. (git push origin edx-issue48-mine)

When my branch is all done & I'm ready to submit it, I squash everything on a clean branch:
git checkout edx-issue48-mine
git checkout -b edx-issue48


# Markdown stuff

I model everything I do after what Tracy already put in https://github.com/hyperledger/education/blob/import-edx-content/LFS171x/docs/the-promise-of-business-blockchain-technologies.md

To get the URL for the video, just right click on the YouTube video and YouTube gives you a menue with the option to copy the URL.

Once I'm done populating all the content, I verify that it matches what's in the course by going through what I've pushed to my fork, on the github site itself.  Then I toggle the Atom package markdown-toc and it pops in an auto-generated table of contents for me & I make sure that it went in the right place.