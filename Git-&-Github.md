## How to create your first PR and contribute code

**Install git and github cli**

Git:
```sh
sudo apt install git
```

Github CLI:
```sh
(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
	&& sudo mkdir -p -m 755 /etc/apt/keyrings \
	&& out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
	&& cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
	&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
	&& sudo mkdir -p -m 755 /etc/apt/sources.list.d \
	&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
	&& sudo apt update \
	&& sudo apt install gh -y
```
For [other operating systems](https://github.com/cli/cli#installation)

After installing Github CLI, you can use `gh login` to setup authentication between git and github


### DETAILED PROCESS:

**Clone the repository**
```sh
gh repo clone davidnoronha1/mira
```

**Create a branch for your modifications**
For any changes larger that a couple files (creating a new package, adding a new executable to a package etc), Create a branch
```
git checkout -b <BRANCHNAME>
```
Eg: `git checkout -b killswitch-node`



**Make your requisite changes**

**Add to git staging & commit**
```sh
git status
```
will print out all modified files

```sh
git add <FILEPATH>
```
To add the file to the upcoming commit

*Note*: Only add the files you modified yourself, avoid adding empty files, cached files, files that have no relation etc.
*Note*: Try to make each commit as ATOMIC (small) as possible and make your commit messages descriptive

```sh
git commit -m "<COMMIT MESSAGE>"
```

**Forking (onetime)**
```
gh repo form
```

This will create your own copy of the master repository which you have push access to so you can upload your changes to github and then you can create a pull request

**Pushing**
```
git push origin <BRANCH>
```
If it says that your local copy is too old then do `git pull upstream master` to fetch the remote changes, you might encounter merge errors which you will have to manually resolve, after successfully pushing you can continue

**Creating a PR**
```
gh pr create
```

### SHORTCUT
```
gh pr create
```
After you have made the requisite changes to the repository, this command takes care of creating a fork and everything.