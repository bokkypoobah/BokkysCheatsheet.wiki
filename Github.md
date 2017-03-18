## Initialise New Repository

    $ echo "# Repo Name" >> README.md
    $ git init
    $ git add README.md
    $ git commit -m "first commit"
    $ git remote add origin https://github.com/bokkypoobah/{RepoName}.git
    $ git push -u origin master

## Git Commands

    # Sync from Github
    $ git pull

    # Add .gitignore
    $ git add .gitignore
    $ git commit -am "Adding .gitignore"; 
    $ git push -u origin master