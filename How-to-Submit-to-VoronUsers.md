# Introduction

This page will provide the information needed on how to submit a modification to the VoronUsers GitHub repository, which will then also be listed on https://mods.vorondesign.com/

The following guide is provided for those familiar with GitHub as well as those that are new to GitHub and would like to use [GitHub Desktop](https://desktop.github.com/).

## Mod Requirements

Before you submit your Mod to VoronUsers you need to read and follow the guidelines provided:

- [Mod Submission Rules · VoronDesign/VoronUsers Wiki · GitHub](https://github.com/VoronDesign/VoronUsers/wiki/Mod-Submission-Rules)

- [How to build a metadata.yml file · VoronDesign/VoronUsers Wiki · GitHub](https://github.com/VoronDesign/VoronUsers/wiki/How-to-build-a-metadata.yml-file)

## 1. Existing GitHub Users

If you are familiar with GitHub, the following steps a required to submit a PR for your mod:

1. Fork the VoronUsers repo to your GitHub account
2. Check out a local copy of your fork
3. Create a separate branch (i.e. **not** `main`)
4. Add your files following the guidelines listed above
5. Open a pull request

Your PR will then be reviewed by the Voron Discord GitHubHelpers team where it will be checked for compliance and errors. They will co-ordinate with you for any updates to the PR that may be required or suggested. Once that process has been completed it will then be considered for approval by the Voron Crew.

You can make comments or post replies in your PR on GitHub:

[Pull requests · VoronDesign/VoronUsers · GitHub](https://github.com/VoronDesign/VoronUsers/pulls)

If you have any questions about the PR processes or requirements, please ask in the [Voron Discord voronuser_mods](https://discord.com/channels/460117602945990666/635687829254701107) channel.

## 2. New Users and GitHub Desktop

The easiest way to submit a mod to the VoronUsers GitHub repo is to use the [GitHub Desktop](https://desktop.github.com/).

For a more detailed explanation on how to use the GitHub Desktop, please read the [GitHub Desktop Help]([GitHub Desktop documentation - GitHub Docs](https://docs.github.com/en/desktop)).

The following is a step by step guide for creating a copy (fork) of the VoronUsers repository (repo) to your online GitHub account. It will then explain creating a local copy of your fork (clone). Then it will explain how to create your mod within your own branch of your cloned fork. It will then take you through submitting your Pull Request (PR). This is the formal submission of your Mod to the VorunUsers repository for consideration.

- If you do not already have one, you will need to create an account on [GitHub](https://github.com/) which is free to use

- Once you have created your account, you will need to download and install [GitHub Desktop](https://desktop.github.com/)

- Now that it is installed, login using your new GitHub credentials

On the "Let's get started!" page select "Clone a repository from the Internet...":

![gettingstartedpng-1](https://github.com/VoronDesign/VoronUsers/assets/4352664/157c560c-ef47-4d60-81ee-b23ded89428a)

Select the URL tab in "Clone a repository":

![clone](https://github.com/VoronDesign/VoronUsers/assets/4352664/43059c32-1c3a-40f4-8940-a67fd3c756da)

Enter the VoronUsers URL to the repository:

`https://github.com/VoronDesign/VoronUsers`

Select a suitable directory to store repositories locally. Then click "Clone"

Note: The VoronUsers repository is quite large (10GB+) and you should store the files on a suitable volume:

![cloneurl](https://github.com/VoronDesign/VoronUsers/assets/4352664/865802fe-34b1-4ab3-9414-c4ab3001df7c)

The VoronUsers repository will then be cloned to your local system.

Note: This can take quite some time (minutes) as the repository is large (10GB+):

![cloning](https://github.com/VoronDesign/VoronUsers/assets/4352664/71039eb0-d351-41f7-aade-1845909b758f)

When it has finished you will be presented with the standard GitHub Desktop screen:

![cloned](https://github.com/VoronDesign/VoronUsers/assets/4352664/ac145c24-c704-4c3c-af85-a24d46e1d3e3)

Note that at the top it shows that your Current branch is set to "main". You now need to create your own branch that you will be submitting to VoronUsers. Click on the "Current branch"  tab and then "New branch":

![branchmain](https://github.com/VoronDesign/VoronUsers/assets/4352664/abfa7473-2d89-4646-98a9-54f2cd1020f5)

Then enter a name for your branch. This will be used as the title of your mod submission:

![newbranch](https://github.com/VoronDesign/VoronUsers/assets/4352664/5230af17-61d7-403c-beb7-f42aa0bd6f9a)

Now that your branch has been created, you need to push it to your fork of the VoronUsers repo:

![publishbranch](https://github.com/VoronDesign/VoronUsers/assets/4352664/1169b3ef-c29b-427b-a46c-31c24fd788f4)

You will then be prompted to fork the VoronUsers repository to your GitHub account. Click "Fork this repository", you can ignore the initial write access comment:

![fork](https://github.com/VoronDesign/VoronUsers/assets/4352664/b66edb99-f6f4-44e9-87e2-400895c20323)

The next screen will ask you how you are planning to use the forked repo. Select "To contribute to the parent project", then click "Continue":

![fork2](https://github.com/VoronDesign/VoronUsers/assets/4352664/aa11ab26-7a57-4096-869c-0a224a399948)

GitHub Desktop will then show you the forked repo in your Repository window. Now click in the "Current branch" tab and click "Publish your branch" to push your branch of the forked repo in your GitHub account:

![forkpublish](https://github.com/VoronDesign/VoronUsers/assets/4352664/78ecbd8d-32f1-448d-98d8-98c54d7d9f43)

Once done, click on the "Show in Explorer" button which will take you to the top of your local clone of the fork of the VoronUser on your system. Click on "printer_mods":

![directorypng](https://github.com/VoronDesign/VoronUsers/assets/4352664/2171db8c-c97e-4319-8c1d-994ec0122ed4)

You now need to follow the guidelines on creating a subdirectory. This should be your GitHub account name. Now, within that directory, follow the guidelines provided:

- [Mod Submission Rules · VoronDesign/VoronUsers Wiki · GitHub](https://github.com/VoronDesign/VoronUsers/wiki/Mod-Submission-Rules)

- [How to build a metadata.yml file · VoronDesign/VoronUsers Wiki · GitHub](https://github.com/VoronDesign/VoronUsers/wiki/How-to-build-a-metadata.yml-file)

When you are happy that you have created your mod directory and files, go back in to GitHub Desktop and you should see a list of the files created/modified. Now commit the changes to your local branch:

![commit](https://github.com/VoronDesign/VoronUsers/assets/4352664/fad69ed2-b164-4561-bb91-64083ebb9b76)

Then push this branch to your GitHub fork of VoronUsers. From the main screen:

![pushorigin](https://github.com/VoronDesign/VoronUsers/assets/4352664/71d1270e-3984-4811-87f8-316c6695acc6)

You can repeat the process of making new commits to your local branch and pushing them to your GitHub fork of VoronUsers as many times as you want.

When you are happy that everything in the Mod, the layout, the documentation, the CAD, etc is ready to be submitted, you can go ahead and submit your Mod by creating a Pull Request (PR). 

Make sure you have pushed any outstanding commits from your branch to your GitHub fork of VoronUsers, then create the Pull Request:

![pullpreview](https://github.com/VoronDesign/VoronUsers/assets/4352664/94c611cd-e219-4ba8-87f9-a0387735e028)

This will then display your Mod branch that you are going to request to be pulled (Pull Request - PR) in to the official VoronUsers main repository. Click on "Create pull request":

![pullrequest](https://github.com/VoronDesign/VoronUsers/assets/4352664/cf2b8977-a02c-4469-9cf5-13b3bf90cd18)

You should then follow any further prompts as presented.

You should then see your PR on GitHub:

[Pull requests · VoronDesign/VoronUsers · GitHub](https://github.com/VoronDesign/VoronUsers/pulls)

Your PR will then be reviewed by the Voron Discord GitHubHelpers team where it will be checked for compliance and errors. They will co-ordinate with you for any updates to the PR that may be required or suggested.

These updates can be made in your local branch and resubmitted to the official repo using GitHub Desktop with the details from above. You can also leave comments and replies in your PR on GitHub in the link above.

Once that process has been completed it will then be considered for approval by the Voron Crew.

If you have any questions about the PR processes or requirements, please ask in the [Voron Discord voronuser_mods](https://discord.com/channels/460117602945990666/635687829254701107) channel.

---
*Guide contributed by [chirpy2605](https://github.com/chirpy2605)*