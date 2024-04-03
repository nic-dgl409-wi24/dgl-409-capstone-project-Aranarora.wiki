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