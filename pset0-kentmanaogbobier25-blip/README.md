[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/1J06WT2d)
# 👋 Welcome to Your First GitHub Quest

Your mission, should you choose to accept it, is to create a digital introduction card about yourself and post it to the web using GitHub. By the end of this quest, you'll have learned the single most important workflow in software development!

Don't worry, it's easier than it sounds. Let's start with a simple way to think about Git and GitHub.

* **Git is like a time machine for your work.** It lets you take "snapshots" (called **commits**) of your project, so you can always go back to a previous version if you make a mistake. It's like having an infinite "undo" button for your entire project!

* **GitHub is the online hub for your projects.** It's where you store your work, share it with others, and collaborate. Think of it like Google Drive, but specially designed for projects with code and text.

Ready? Let's begin!

## 🚀 The Core Workflow

This is your main quest! Follow these four steps to make your mark.

### Step 1: Clone the Repository

First, you need to get a personal copy of this project from GitHub onto your own computer. This is called **cloning**.

> 1. On this repository's main page on GitHub, click the green **`< > Code`** button.
> 
> 2. Make sure `HTTPS` is selected, and click the copy icon next to the URL.
> 
> 3. Open your terminal (or Git Bash on Windows) and type the command below, pasting the URL you just copied:
> 
>     ```bash
>     # This downloads the project folder to your computer
>     git clone PASTE_YOUR_URL_HERE
>     ```
> 
> 4. Great! Now, navigate into your new project folder using the `cd` (change directory) command. The folder name is usually the same as the repository name.
> 
>     ```bash
>     cd name-of-the-repository-folder
>     ```

### Step 2: Create Your File

Now that the project is on your computer, you can add your own masterpiece! We'll create a special file called a Markdown file to introduce yourself.

> 1. Create a new file named `introduction.md` in the project folder. You can do this with a code editor like VS Code, or by right-clicking in your file explorer.
> 
> 2. Open the file and introduce yourself! This is your space to shine. Talk about your hobbies, your favorite subject, a project you dream of building, or your favorite GIF!
> 
> 3. **Style it up with Markdown!** Markdown is a simple way to format text. Here’s a mini-cheatsheet:
> 
>    ```markdown
>    # This is a large heading for my name
> 
>    My name is... and I'm excited to learn about GitHub!
> 
>    **My Hobbies:**
>    * Playing video games
>    * Reading sci-fi novels
>    * Building cool things
> 
>    Here's my favorite coding GIF:
>    ![Funny Coder GIF](https://media.giphy.com/media/L1R1tvI9svkIWwpVYr/giphy.gif)
>    ```

### Step 3: Commit Your Changes

You've done the work, now it's time to save it to your project's "time machine." This is a two-step process: first you **add** the file to a staging area, then you **commit** (save) it with a descriptive message. Think of it like putting an item in a box (`add`) and then sealing and labeling the box (`commit`).

> 1. First, tell Git you want to include your new file in the next snapshot.
> 
>     ```bash
>     # This "stages" your file, adding it to the box
>     git add introduction.md
>     ```
> 
> 2. Now, save the snapshot with a clear message that explains what you did.
> 
>     ```bash
>     # This seals and labels the box so you know what's inside
>     git commit -m "Create my personal introduction file"
>     ```

### Step 4: Push Your Work

Your snapshot (commit) is saved on your computer, but now you need to send it up to the GitHub cloud so your teacher and classmates can see your work. This is called a **push**.

> 1. Use this simple command to send your committed changes up to GitHub:
> 
>     ```bash
>     # This ships your saved commits from your computer up to GitHub
>     git push
>     ```
> 
> 2. **Mission Complete!** Go back to the repository on GitHub in your browser. Refresh the page, and you'll see your `introduction.md` file! You've just completed the fundamental workflow of a developer.

## 🎉 Congratulations!

You now have hands-on experience with the most important concepts. Here's a quick recap and a look at what's next.

### Key Terms You Just Used

* **Repository:** The project folder, both on your computer and on GitHub.
* **Clone:** To create a copy of a remote repository on your local machine.
* **Add:** To track changes in your files.
* **Commit:** To save your changes and create a snapshot.
* **Push:** To send your saved commits from your local machine up to your remote repository on GitHub.

### Where to Go From Here?

* **Experiment!** Try editing your `introduction.md` file again, then add, commit, and push the changes. See how the file updates on GitHub.
* **Customize Your Profile:** GitHub lets you create a special repository with the same name as your username. The README file in that repository will show up on your main profile page! Learn more in ["Managing Your Profile README"](https://docs.github.com/en/github/setting-up-and-managing-your-github-profile/managing-your-profile-readme).

### Explore More Resources

* [A short video explaining what GitHub is](https://www.youtube.com/watch?v=w3jLJU7DT5E)
* [Understanding the GitHub flow](https://guides.github.com/introduction/flow/)
* [GitHub's Learning Lab](https://lab.github.com/)
