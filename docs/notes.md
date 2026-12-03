# Technical Notes – Docker and GitHub

## 1. Problems I Faced While Using Docker

### Problem 1: Virtualization and WSL 2

At the beginning of the assignment, I had difficulty running Docker Desktop on my Windows computer because of the virtualization requirements.

I needed to check the virtualization settings and WSL 2 requirements. After preparing the environment correctly, Docker Desktop started working, and I was able to build and run my containers.

From this problem, I learned that Docker needs more than just the project files. The computer must also have the correct environment and settings.

### Problem 2: PHP Container Stopping (Exited 255)

While working on the project, I noticed that the PHP container had stopped with an `Exited (255)` status.

I checked the Docker logs, reviewed the application setup, and rebuilt and tested the containers. After the changes, the problem did not appear again during testing.

I could not confirm the exact reason for exit code 255, but this experience taught me how to use Docker logs and container status commands when something goes wrong.

### Problem 3: CSS and JavaScript Files Returning 404

After running my project in Docker, the homepage loaded, but some CSS and JavaScript files were not loading correctly.

The problem happened because the application used different paths in XAMPP and Docker.

In XAMPP, the project runs at:

`http://localhost/news-portal/`

In Docker, it runs at:

`http://localhost:8080/`

The application was generating links containing `/news-portal/`, which did not match the Docker directory structure.

To solve this issue, I updated the `url()` function in `includes/functions.php` so it could detect the correct base path automatically.

After this change, the CSS and JavaScript files loaded correctly in both XAMPP and Docker.

## 2. Lessons I Learned from Git and GitHub

During this assignment, I learned the difference between using Git locally and uploading my work to GitHub.

Some important commands I learned were:

- `git init` to initialize a Git repository.
- `git status` to check the status of my files.
- `git add` to stage changes.
- `git commit` to save changes locally.
- `git push` to upload commits to GitHub.
- `git log --oneline` to view my commit history.

I also learned that commit messages should clearly explain the changes made to the project.

Another important lesson was using `.gitignore` to prevent private files, such as `.env`, from being uploaded to GitHub.

I understood that Docker volumes are useful for keeping database data even when containers are stopped or recreated.

## 3. Conclusion

This assignment helped me understand how to run a PHP application and a MySQL database using Docker containers.

I also learned how to solve basic Docker problems, manage my project with Git, and publish it on GitHub with clear documentation.

Most importantly, I learned how to prepare a project so another developer can download and run it by following the instructions in the README.


## 4. Assignment #3 – Cloud Deployment on iximiuz Labs

### Cloud Platform
I used iximiuz Labs Docker Playground to deploy my News Portal project in a cloud-based Linux environment. The playground provided Git, Docker, and Docker Compose.

### Deployment Steps
1. Started a Docker Playground.
2. Cloned my project from GitHub.
3. Created the `.env` configuration file.
4. Configured the database passwords.
5. Updated the Docker port mapping to allow external access.
6. Built and started the PHP and MySQL containers using Docker Compose.
7. Exposed port 8080 and tested the website in a private browser window.

### Problems and Solutions

**Problem 1: Docker was not installed**

I initially used an Ubuntu Playground where Docker was not installed. I solved this by switching to Docker Playground, which already included Docker.

**Problem 2: Website accessible only through localhost**

The application was initially bound to `127.0.0.1`. I changed the port mapping so the playground could access port 8080.

**Problem 3: Public link connection error**

The public link initially displayed an upstream connection error. After testing the port and changing the exposure settings, I successfully opened the website through an external link.

**Problem 4: Limited playground lifetime**

The free playground has a limited session duration. The website stops working when the session expires.

### Final Result

The application and MySQL containers ran successfully. The website was accessible through a public iximiuz link and was tested in a private browser window without logging into iximiuz.

This deployment was successful as a temporary cloud experiment, but iximiuz Playground is not a permanent production VPS.
