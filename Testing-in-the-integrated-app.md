# Viewing/testing your changes in the integrated app:
1. Clone the mentorpal beanstalk app: https://github.com/mentorpal/mentorpal.org-beanstalk-app
2. Open the beanstalk repo in visual studio and within docker-compose.yml, look under "services" to find "admin", change the value for "image" from "uscictdocker/mentor-admin:x.y.z" to "mentor-admin:latest"
   * To open the repo in visual studio, run this command from the repos root directory: $ code . 
3. Create a new folder in the repos root directory called "env/test"
4. Under the new env/test directory, create a new file called ".env"
5. Contact Kayla? for the contents of the .env file.
6. Startup a docker daemon and leave it running (in its own terminal): $ sudo dockerd
7. Build a new mentor-admin docker image (run this from the mentor-admin root directory): $ sudo make docker-build
   * This command may take a few minutes to finish, and must finish before moving on
8. In the beanstalk repo root, run: $ sudo make run
   * This command may take a few minutes to finish, and must finish before moving on
9. Open your preferred web browser and go to "local.mentorpal.org/admin"