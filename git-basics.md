Back to [[Home]]

About [git](http://git-scm.com/), the fast version control system. A good online book:

* Scott Chacon, [Pro Git](http://progit.org/book/), APress, 2009, a Creative Commons book.

Most useful commands:

To config git and clone the gtk-fortran remote repository:

    git config --global user.name "My name"
    git config --global user.email "My email"
    git clone git@github.com:jerryd/gtk-fortran.git

To work on a branch:

    git checkout master
    git status

To update from remote repository:

    git fetch

To update a branch from remote repository:

    git pull origin
    git pull origin gtk3

To add a new file in the index:

    git add file.f90

To commit changes:

    git commit
    git commit -a -m "message"
    git push origin master

To obtain the list of branches:

    git branch 

To delete a local branch:

    git branch -d name_of_the_branch
    git branch -D name_of_the_branch

To delete a remote branch:

    git push origin :name_of_the_branch

To graphically visualize the history and solve problems:

    gitk

Back to [[Home]]