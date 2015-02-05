The team uses GitHub as a platform over which team members can work on the project and document their work as well as take advantage of a version control system. Because communication, and almost every work in the team must be done here, as a requisite for anyone interested in getting involved, a GitHub account is mandatory, as well as knowing the basics of Git (cloning a repository, commiting changes, pushing, and pulling, other things like branching or merging can be really useful but are not strictly required), the [tutorials](tutorials) have some very useful links that can help with this.

# How do we use Git

Git is famous for being able to adapt basically to any workflow you can imagine, so just pulling and pushing does not provide a uniform way of working for the team and can be really problematic if people do things differently. This is why the following aspects are important:

* Once commits are upstream on the master branch, no reset hard changes can be done, if a breaking change was accidentally pushed, then a new commit fixing it should be pushed after as soon as possible, people should test what they are pushing to prevent this sort of situation.

* Upstream branches are intended to be used for having different versions of the repository that concern everyone in the team, creating a branch for every team member's part of the project is NOT good, as this defeats the purpose of using Git for collaborating among team members. We think the size of each repository is not big enough to create upstream feature branches.

* Tags can be used to mark stable points of the repository or to mark when we went to a robotics tournament.

* We forbid any kind of upstream rebasing because this would require everyone to know how to recover from it to, if anyone is comfortable with rebasing, it must be used in a way that does not bother anyone else.

* While working on kauil's computer or the remote station's computer, email and name should be specified everytime a commit is done. This should be done because neither the two computers has a configured name and email on git for identifying who made a commit if different people make commits on these computers. Every time you make a commit on kauil's computer or in the remote station computer use this:

`git commit --am "Description of the commit" --author="Author Name <email@address.com>"`



If you want to read further on how other projects use Git to gain some insight on its flexibility the [git-flow](http://nvie.com/posts/a-successful-git-branching-model/) is an example of a somewhat complex git workflow, the [github-flow](http://scottchacon.com/2011/08/31/github-flow.html) is the one GitHub itself uses internally as a company and is also much simpler.

# How do we use GitHub

GitHub as opposed to Git enforces some workflows, there is [one](https://guides.github.com/introduction/flow/index.html) for people that use it as single users, but a much more centralized one for organizations, we use the second one because it provides much more control as a team and can be easily linked from outside, which wouldn't happen if everyone had a clone of every repository in it's GitHub account. This means every team member will be assigned edit permissions on several repositories of the ['Robots de Rescate'](https://github.com/Robots-de-Rescate) organization, and their work has to be pushed there for it to be considered part of the team, it's not enough to have a working version of the project if it's still not in the organization's repositories. 

Repositories on the organization have a specific purpose which is shown in the description, creating several copies of a repository or mostly similar ones is discouraged. Also, repositories don't need to necessarily contain code, there are already some for electronic designs and mechanical designs. 

But the idea of using GitHub goes beyond grouping repositories with code in an organization, we intend to use it to communicate among team members and report the status of every sub project being developed, so that people who require to be graded on it, can be, without generating extra reports that will just make people waste precious time and effort in something that won't make it to the future generations of the team or the rest of the team members (reports in PDF formats or powerpoint presentations are lost when passing them around and they are not a reliable way of documenting and reporting progress in a team where everyone should be in contact, other tools like dropbox can be useful but don't offer the advantages of version control, or making wikis, displaying README files, or evaluating who made some change to the folder). 

The way we intend to implement this is through project pages, the [Current Projects](current-projects) page has a list of projects that need worked or are being worked on, every element of the list has is't own project page in which an in depth description of the project can be found, as well as required skills. When someone decides to start working on a project they should edit the page and add their names as responsible, then a progress section will be created where a a log of events relevant to the project will be written every time an update is relevant, they should report progress, or difficulties found while working on it, this should communicate important things to team members and the teacher even when no direct contact is available, but in any case oral communication won't replace logging the progress here because oral communication won't get to everyone, or won't be useful for other people who wish to contribute.

We also created a [Results](Results) page that will hold a list of experiments done related to the project, the idea is to use this as a reporting system of results as opposed to pdf files, the idea is to have one place with all that has been already tested and which can in the future turn into Academic papers (a publication requires results otherwise it will not be an actual scientific research).

# Working on STM32 repository
So far we have been creating code in an organized way, by creating libraries for each application that the STM32 microcontroller does. By creating libraries, we are creating blocks of code that enable us to debug our code in an easier way, instead of having a lot of code on main.c,  If there is a new project to be developed on the STM32, it is required  create a library that contains functions that will be inserted on main.c


# How and when to edit the wiki

The purpose of using a wiki style of documentation is that any team member can contribute to it and also watch everyone's else work. This means everything here can be changed, for example this very page is not set in stone, if some improvements are found to be useful to the workflow they CAN an SHOULD be added to this same page, in order to make everyone aware of it, of course, this kind of changes in particular should be agreed upon beforehand between the team, in a meeting or with the teacher. And as this page, every other page can be modified when required, as long as good communication is held between team members things should run smoothly.

The documentation should be distributed between README pages and the wiki, all information that will be changing constantly as development of projects progress should NOT be added to the wiki because this would duplicate places where people working on projects should update information and it's very probable that they won't even know they have to update it too. Instead the wiki has general information about the project, or information that is very unlikely to change constantly in the future. This means that for example a description of files found on a repository should be on a README, but a tutorial on how everyone should set a development environment for the STM32 should be on the wiki. Instead, when required a README should link the wiki and vice versa.

The only exception to the rule above are Project pages, these will be updated constantly and must all be on the wiki, this is because projects not necessarily relate directly to a README or just one repository, and everyone's project page should be in the same place, we think the wiki is the best for this purpose.

All the wiki is found in the repository [wiki-general](https://github.com/Robots-de-Rescate/wiki_general), we would like to have one wiki for the organization but GitHub currently does not support it, right now (As of January 2015) it's only possible to add wikis to repositories, and because we have several different repositories, it would be really messy and difficult to track where pages belong if every repository had it's own wiki, this is why all other wikis except this one are disabled.

Editing a page is simple through GitHub's interface, just click on the "Edit" button and make changes to the markdown of the page. Then save them with a message telling others what you did to the page. If you are unfamiliar with the markdown syntax GitHub will try to provide some hints on how to use it on the editor but to be sure you should read the [GitHub Flavored Markdown Guide](https://help.github.com/articles/github-flavored-markdown/).

##### Adding images

In the end, the way GitHub implements wikis is through git repositories. The repository for this wiki can be cloned locally using the command `git clone https://github.com/Robots-de-Rescate/wiki_general.wiki.git`, every new page is created on the root of this repository as an .md file (when using markdown), if images are required on a page the content of this repository must be edited locally because currently GitHub does not provide an interface for doing so. If a page is going to have images a folder must be created on the root of the repository with the name of the page, then the .md file of the page and the required images must be copied to it, finally to embed the images on the page use the syntax `![alternate text](<Folder Name>/<picture name with extension>)` an example can be seen on the [Kauil](Kauil) page. Adding them this way helps to keep the repository organized and not require naming all images differently, and hopefully for us this does not change the syntax we use to create links to the page, for example even though the file Kauil.md is inside a folder, it can be linked using the syntax `[Kauil](Kauil)`.

In cases where images have been edited, like the annotations added to the kauil image or they are diagrams, the editable file should be uploaded too so other people can change it when necessary. So far there are some powerpoint diagrams and svg files created using [Inkscape](https://inkscape.org). In any case to embed them on the wiki, a screenshot or an export to jpg or png is required.
