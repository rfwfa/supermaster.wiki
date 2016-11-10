### How to get code from https://github.com/rfwfa/supermaster

* 1. Download zip file and extract to your workplace
* 2. Install git, go to your workplace, run in command line
`git clone https://github.com/rfwfa/supermaster.git`

### How to get access to commit in https://github.com/rfwfa/supermaster
(flow can be changed)

* Public your github's nick_name in https://russianautomation.slack.com/archives/pm and CC @korvinca
* PM's will approve you and will give me know
* I will add you as Collaborator in rfwfa/supermaster
* You will get an invitation on your email, accept the invitation
* On your Ubuntu with LiClipce
  - install git `sudo apt-get install git`
  - go to ~/workspace or other dir there your projects are placed
  - run code below

`git clone https://github.com/rfwfa/supermaster` #clone repository

`cd supermaster`

`git status` #get status

On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean

`git branch -r` #list of all remote branches

  origin/HEAD -> origin/master

  origin/master

`git checkout -b your_team_#` #create new local branch based on master. Switched to a new branch your_team_#

### Posp your final code (files). 
You can add this dir in LiClipce and past yor changes in files, delete or create new dir/files.

The best practice is running Python style guide checker like a pylint - https://www.pylint.org  or pep8 - https://pypi.python.org/pypi/pep8 before do commit in repository
- install pylint
- `pylint <file>`

# Push in rfateam2/rfa repository
Make sure you did the changes in your branch. 
`git status`

`git log`

`git add -all` # or - `git add <file>`

`git commit -m “message in commit”` 

`git push origin your_team_#` #save your new branch to github