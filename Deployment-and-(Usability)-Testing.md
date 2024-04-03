## Define the hosting platform:
- For the deployment of our project, I chose the cPanel environment provided by imgd.ca. cPanel offers a user-friendly interface for managing web hosting accounts, making it an ideal choice for hosting our project. Through imgd.ca, I have access to cPanel, allowing for straightforward setup and deployment of our project, including both its frontend and backend components.

## Deployment Steps:
- **Setting Up cPanel for my Course:**

  - I created a subdomain for my project, named https://dgl409.aarora.imgd.ca/, within the cPanel environment.
  - Enabled Force HTTPs Redirect to ensure secure connections for our users.
  - Tested the URL to ensure proper setup.

- **Exploring the File Manager:**
  - I utilized cPanel's File Manager to manage files and directories for our project.
  - Uploaded project files and folders using drag-and-drop functionality.
  - Practiced creating, organizing, and deleting files/folders within the File Manager to ensure familiarity with the interface.

- **Backup my Local WordPress Site:**

  - I logged in to my WordPress dashboard on my local development environment.
  - I installed and activated the UpdraftPlus plugin.
  - Using UpdraftPlus, I created a full backup of my WordPress site, including files and the database.

- **Prepare my cPanel Environment:**

  - I logged in to my cPanel account provided by imgd.ca.
  - Navigated to the File Manager and located the public_html directory where my WordPress site will be hosted.

- **Upload Your WordPress Backup:**
  - In the cPanel File Manager, I navigated to the public_html directory.
  - Uploaded the backup files I created using UpdraftPlus to this directory.

- **Restore my WordPress Backup:**

  - Accessed the WordPress dashboard on my live site.
  - Utilized the UpdraftPlus plugin's restore feature to import the backup files and restore my site.

- **Update WordPress Configuration:**

  - Updated the wp-config.php file with the new database credentials provided by cPanel.
  - Verified that the site URL and other settings in the WordPress admin panel were configured correctly for the live environment.

- **Test my Site:**

  - Visited my live site's URL in a web browser to ensure everything was working as expected.
  - Tested various pages, functionality, and forms to confirm that the migration was successful.

- **Finalize Settings:**

  - Adjusted settings for caching, permalinks, SSL, and other configurations in the WordPress admin panel to match the live environment.

- **Install SFTP Extension in Visual Studio Code:**

  - Open Visual Studio Code and navigate to the Extensions view by clicking on the square icon on the sidebar or pressing Ctrl+Shift+X.
  - Search for "SFTP" in the Extensions Marketplace and install the "SFTP" extension by Natizyskunk.

- **Configure SFTP Settings in Visual Studio Code:**

  - Once the extension is installed, click on the gear icon in the lower-left corner of the sidebar and select "SFTP: Config".
  - Add a new SSH configuration by clicking on the "Add New SSH Config" button.

- **Enter the following details:**
  - name: A name for my SSH configuration.
  - host: my cPanel server hostname or IP address.
  - username: The FTP username I created in cPanel.
  - password: The FTP password I created in cPanel.
  - remotePath: The directory path where my WordPress site will be hosted (e.g., /public_html).
  - Save the configuration.

- **Test Your Site:**

  - Visit your live site's URL in a web browser to ensure everything is working as expected.
  - Test various pages, functionality, and forms to confirm that the migration was successful.

## To make this project work locally:
- User needs to download Wordpress locally.
- Instal the zip files from the updraft plugin backup folder.
- Upload the file through updraft locally.
- By clicking existing data available.
- And upload the zip files.
- I added the SQL file. The user can upload that through php my admin to make it work locally.

## User Testing Documentation
### Project 1: Urban Glide - Meet Project

- Date: March 28, 2024

- Objective: To evaluate the user experience and functionality of Urban Glide, a meet-up planning application.

#### Methodology:
- Meet gives me an overview of Urban Glide's features, including creating and joining events, setting preferences, and messaging other users. As a user, I was tasked with performing specific tasks, such as finding the nearest scooter by adding a zip code.

#### Findings:

- The search scooter was very straightforward, and I appreciated the ability to search on specific locations.
- Navigation through the web app was intuitive, and the search feature effectively displayed nearby scooters based on location.
- I encountered some issues with the mobile screen. I explained to him how he could fix those.
 
#### Next Steps:
- Minor UI and UX improvements to streamline the site’s responsiveness.
- Consider incorporating additional social features to enhance user engagement.

### Project 2: The Fit Finder - Shyam Project

- Date: March 30, 2024

- Objective: To assess the usability and effectiveness of Shyam The Fit Finder, a fitness recommendation app.


#### Methodology:
- Shyam gave me an overview of The Fit Finder's features, including personalized workout recommendations, nutrition tracking, and progress monitoring. As a user, I was tasked with setting fitness goals, tracking a workout session, and exploring nutrition recommendations.

#### Findings:

- I appreciated the personalized workout recommendations based on my fitness goals and activity level.
- The activity-finding feature was intuitive and allowed for easy-to-find activities nearby.

#### Next Steps:

- Continue refining workout recommendation algorithms based on user feedback and preferences.
- Suggestion to improve the activity level screen for smaller screen size

### Project 3: Simplified -  Jenelle Project

- Date: April 1, 2024

- Objective: To evaluate the user experience and functionality of Jenelle Simplified, a UI and UX learning web application.

#### Methodology:
- Jenelle provided me with an overview of Jenelle Simplified's features, including lessons on UI design principles, UX best practices, and interactive exercises. As a user, I was tasked with navigating through the website, completing lessons, and providing feedback on the learning experience.

#### Findings:
- I found the website layout clean and easy to navigate, with intuitive menu navigation and clear lesson organization.
- The lessons were well-structured, with informative content and interactive elements that facilitated learning.
- I appreciated the inclusion of real-world examples and case studies to illustrate key concepts in UI and UX design.

#### Next Steps:
- Minor UI and UX improvements to streamline the site’s responsiveness.
- Consider incorporating additional social features to enhance user engagement.