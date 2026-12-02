# # Setup

## Create project directory and clone project

### Create and access directory for assignment 13

```bash
mkdir a13

cd a13/
```

### Clone Module 12 github repo and copy files to project

```bash
git clone git@github.com:kaw393939/module13_is601.git .
```

**Check all files in directory**

```bash
dbalicky@DB-PC:~/FA_is601_projects/a13$ ls -la
```

**Remove .git to set up new git repo**

```bash
rm -rf .git
```

### Open project directory in VSCode

```bash
code .
```

## Set up venv and github repo

### Set python version to 3.11.15

```bash
pyenv local 3.11.15
```

**Add .python-version to gitignore file**

### Create and activate venv

```bash
python3 -m venv venv

source venv/bin/activate
```

### Initialize git repo and set remote github repo

```bash
git init

git remote add origin git@github.com:dbalicky/FAIS601_m12.git
# or git remote set-url origin git@github.com:dbalicky/FAIS601_m12.git
```

### Initial commit and push

```bash
git add .

git commit -m 'Initial commit'

git push -u origin main
```