# How to update content

If you are going through the curriculum and you found a typo or a bug, please help us fix the content!

By doing so, you would be helping us improve the content for the next generation of students.

**To create new issues or PR go to:**
[https://github.com/garageScript/c0d3-app](https://github.com/garageScript/c0d3-app)

# Steps

Before we create "New pull request" we need to create "New issue."

![image1](https://github.com/garageScript/c0d3-app/assets/1410462/3e90f376-dd96-4214-a677-5b7a33af8f62)

First create an issue describing the bug. Make sure to notify engineering team to label the issue once you have submitted an issue. (You will not be able to label issues on your own unless you are on the engineering team).

This is good enough! Feel free to stop here if you like. At any project you work on or use in the future, you would be adding a lot of value just by creating an issue and documenting a bug. Depending on the severity, the bug or issue will be fixed by the engineers or other open source contributors. Please don't take it personally if they decide to close your issue without doing anything. There is always a good reason for that.

**If you want to continue and help fix some of the curriculum issues, continue below!**

## Contribution

This section will teach you how to contribute! If you get stuck and don't understand any of these steps, please ask on discord. Your questions will help us improve this doc for the future students.

### Prerequisite

Before you start, please make sure you have fully completed [JS0](https://www.c0d3.com/curriculum/js0) with all challenges
approved. JS0 touches on the git basics that this guide will not cover.

- Make sure you have [yarn](https://classic.yarnpkg.com/lang/en/docs/install/) and NodeJS installed.

**Click "New issue"**

![image2](https://github.com/garageScript/c0d3-app/assets/1410462/3fa7ca2d-50d2-4630-ab5a-e4d0bb061a06)

Describe the issue and give appropriate title. Then click "Submit new issue" button.

### Forking and cloning the repository

1.  Click on the button in the top right corner with the text Fork to create a copy of this repository.

![image3](https://github.com/garageScript/c0d3-app/assets/1410462/62b97a27-deae-4fb7-8e38-8ec8d01c681f)

2.  After forking you will be redirected to your fork repository page, click on the "Code" green button and copy the ssh or https url.

![image4](https://github.com/garageScript/c0d3-app/assets/1410462/367a6bac-1dab-4b16-9210-cf0287c452d4)

3.  Navigate to your terminal and clone `git clone *url-goes-here*`
4.  `cd c0d3-app` After cloning, you will want to change the current directory to the `c0d3-app` folder that was created (Clone to your desktop).
5.  If you cannot see the c0d3-app folder, type the directory manually in your file explorer. You can also type `dir` or `ls` in command prompt to check the folder has been created.

![image5](https://github.com/garageScript/c0d3-app/assets/1410462/cfa4a5de-0705-44d9-8e98-4b9048e91fb0)

Now you have the code base! Next, you want to find the file you need to make changes/ update. Search for a string in the content that you are reading.

### Making changes/updates

This is a specific example for this case. You may search different keywords depending on the issue or bug that needs to be addressed.

**Search: "Type a few characters"**

![image6](https://github.com/garageScript/c0d3-app/assets/1410462/54836e37-7f48-4fe7-91b3-a2583789b7d1)

We will make a change in this JS3 content `preflight.mdx` file.

An MDX file is a dictionary file used by MDict, a multi-language dictionary application for Windows and mobile platforms. Because MDX files are plain text files, you can open them in any text editor, such as Microsoft Notepad (Windows) or Apple TextEdit (Mac). However, if you plan to edit an MDX file, you should open it in a source code editor, such as Microsoft Visual Studio Code (cross-platform) or the code editor of your choice.

* Open the file and make changes

![image7](https://github.com/garageScript/c0d3-app/assets/1410462/bd9e0463-0b71-4756-a28c-6841c273bde4)

* Type `git status` in command prompt

![image8](https://github.com/garageScript/c0d3-app/assets/1410462/da91a43b-5936-4978-bd4c-d83e777e7a64)

* Type `git diff` in command prompt

![image9](https://github.com/garageScript/c0d3-app/assets/1410462/1fbddb35-f9fa-4129-9b61-7f26f608c4a0)

* Type `git add .` This will add all the changes in the folder. As a SWE in a company, you would normally not use `.` because it might introduce a lot of unwanted changes. In this case, we typed `git add content/lessons/js3` to specify what we want to add.

* Type `git commit --m '*type short message to describe the change*'` - if you just type `git commit` without `-m 'message'` then you may see this screen.

![image10](https://github.com/garageScript/c0d3-app/assets/1410462/037a931f-348b-452f-8d4f-912d9fc5e12a)

* If you see the above screen, type your message to describe the change and click 'esc' then type `:x` to exit out from vim and go to the terminal.

![image11](https://github.com/garageScript/c0d3-app/assets/1410462/83d8b1fa-dd80-4a2e-bb2c-7936f3db68ea)

* It should bring you to a screen like below once you escape out the previous screen.

![image12](https://github.com/garageScript/c0d3-app/assets/1410462/48b658a3-514b-4ae2-8c8f-397ae4aaff70)

* Type `git status` to check the changes we have made

![image13](https://github.com/garageScript/c0d3-app/assets/1410462/254bf884-ae12-4676-b652-b127ecf3a0a9)

* Type `git push`, you will be asked to authenticate (sign in) to GitHub. Once you do, you will see below screen.

![image14](https://github.com/garageScript/c0d3-app/assets/1410462/0eb5f061-7aac-4311-acb8-218217b0e1f9)

* We are NOT done yet! We pushed the changes/updates to our own fork. Now we need to send a request to update the upstream master branch (original) repo. Go back to GitHub repository and click "New pull request"

![image15](https://github.com/garageScript/c0d3-app/assets/1410462/07ba46ed-1955-45db-bed6-2751b9f3e274)

* You will be brought to below screen

![image16](https://github.com/garageScript/c0d3-app/assets/1410462/09f6a933-a953-4b88-883b-d192c76aa0dc)

* Change the compare repository to your repository copy

![image17](https://github.com/garageScript/c0d3-app/assets/1410462/1cc35f22-1d9f-4570-88f4-d0bae61927fe)

* And boom! We have made our official request to the upstream master branch (original copy)!

![image18](https://github.com/garageScript/c0d3-app/assets/1410462/f333360f-a802-41df-96d3-2d890a824e02)

* Wait! We are not quite done yet! Go back to your ISSUE you requested and post your pull request link

![image19](https://github.com/garageScript/c0d3-app/assets/1410462/a3678461-a11d-40ee-b81a-0aa9191d5111)

![image20](https://github.com/garageScript/c0d3-app/assets/1410462/a9b2f9e5-2246-46aa-ace4-ee0689f223b3)

## Additional learning material

* CI (aka Continuous Integration): This runs the entire test that we have to make sure your change didn't break anything. Sometimes when engineers write code, they may accidentally break existing functionality. Tests are there to make sure that doesn't happen.

* Vercel Deployment: This is called CD (Continuous Deployment). Your change is deployed into another server. You can view details and click on the generated link. This allows us to look at and play around with the changes on a separate site.

* Code Cov: This is called `Code Coverage.` When engineers write code, they must also write tests. Sometimes engineers get lazy and write 100 lines of code and only write 1 test. Code coverage tool runs the tests and lets you know what % of your code is covered. We require 100% coverage. Meaning:

![image21](https://github.com/garageScript/c0d3-app/assets/1410462/85e8f87e-9c6d-4c7d-86a8-ce07761846bc)

100% code coverage means there are at least 2 tests for the `sampleFunction`: One to make sure it returns 5 and the other to make sure it returns 10.

The last one is a CD deployment for our UI library. You can click the details and then on the link to see our UI library.

![image22](https://github.com/garageScript/c0d3-app/assets/1410462/689544ee-e9c4-41ca-8e10-17b613f4fc26)

![image23](https://github.com/garageScript/c0d3-app/assets/1410462/f6fe0766-dad9-449c-9a50-9b6dfa54f39c)

Thank you for contribution!