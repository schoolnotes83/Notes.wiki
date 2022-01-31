commit fixes changes and contains link to prev commit
branch - work parralel var versions


Git clone [repo link] to root folder or specified folder
creates local version and watch it.
clones master branch

cd to cloned repo folder

git checkout -b develop 
creates develop branch of master
git push origin[dest of root] develop[ branch to push]

add and edit files

create solution in develop

git add - add file under version control

git commit -m"commit note" - send changes

git push [--set-upstream ?] origin develop

git status shows diff between local and server
git pull get changes from changes
git merge - merge branches