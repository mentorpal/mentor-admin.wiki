# After making changes to the repository and you would like to view/test your changes in the integrated app:
1. Clone the mentorpal beanstalk app: https://github.com/mentorpal/mentorpal.org-beanstalk-app
2. Open the beanstalk app in visual studio and within docker-compose.yml, look under "services" to find "admin", change the value for "image" from "uscictdocker/mentor-admin:x.y.z" to "mentor-admin:latest"
3. Startup a docker daemon and leave it running (in its own terminal): $ sudo dockerd
4. Build a new mentor-admin docker image (run this from the mentor-admin root directory): $ sudo make docker-build
   * This command may take a few minutes to finish, and must finish before moving on
5. In the beanstalk repo root, run: $ sudo make run
   * This command may take a few minutes to finish, and must finish before moving on
6. Open your preferred web browser and go to "local.mentorpal.org/admin"