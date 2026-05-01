# Contributing
## On the Jetson
We are doing this by generating a separate ssh key per person (e.g., `~/.ssh/id_ed25519_aaron` for aaron).

After adding that ssh key to your github account. We clone the repo with convention `firstname-githubrepo`, so for this repo `firstname-stereo-pipeline`.

We then create a local git config for each repo that has 3 elements: username, email, ssh-key path. This allows for operations within that repo to point to a specific person

To do this:

Create ssh key (replace the email@email.com with your email and firstname with your firstname). If your firstname matches someone else's - then you can add your first initial too
```
ssh-keygen -t ed25519 -C "email@email.com" -f ~/.ssh/id_ed25519_firstname
```
See github ssh-key setup instructions here: https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

Then clone the repo. And inside the repo set
```
git config user.name "Username"
git config user.email "email@email.com"
git config core.sshCommand "ssh -i ~/.ssh/id_ed22519_firstname"
```
Replace `Username` with First Last or with your github username (this doesnt matter because GitHub uses your email to push properly - the user.name just gets put into commit messages). Replace `email@email.com` with your email. Replace `id_ed22519_firstname` with your ssh key under `~/.ssh/`

That will ensure that commits/pushes within that repo will belong to the correct person. Drawback being that each person has their own repo folder they work in.

## How to ssh into the Jetson
We are using tailscale for easy ssh into the machines. Tailscale is a secure way to ssh without the use of vpn it creates a "tailscale ip" that stays the same across all networks and devices - so you just have to have Tailscale installed on both machines (2 line bash install and setup)

We use a neufr email account and shared password to use tailscale across the jetson devices.

<INSERT INSTRUCTIONS>