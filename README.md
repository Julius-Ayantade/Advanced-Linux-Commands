# Mini Project-Advanced Linux Commands
---

**File Permissions and Access Rights**

Understanding how to manage file permissions and ownerships is crucial in Linux. This project explains control access to files and directories, ensuring the security and integrity of your system. 

In Linux, managing file permissions and ownership is vital for controlling who can access, modify, or execute files and directories. 


**Numeric Representation of Permissions**

In Linux, permissions are represented using numeric values. Each permission **(no permission, read, write, and execute)** is assigned a numeric value:

* **no permission = 0**

* **read = 4**

* **write = 2**, and

* **execute = 1**


These values are combined to represent the permissions for each user class. lets consider a few examples.


**Permissions Represented by 7**

* 4(read) + 2(write) + 1(execute) = 7

* Symbolic: rwx

* Meaning: read, write, and execute permissions are all granted.

* Example Context: A script file that the owner needs to read, modify, and execute.


**Permissions Represented by 5**

* 4(read) + 1(execute) = 5

* Symbolic: r-x

* Meaning: read and execute permissions are granted, but write permission is not.

* Example Context: A shared library or a command tool that users can execute and read but not modify.


**Permissions Represented by 6**

* 4(read) + 2(write) = 6

* Symbolic: rw-

* Meaning: read and write permissions are granted, but execute permission is not.

* Example Context: A document or a configuration file that the owner needs to read and modify but not execute.


**Understanding User Classes from a Permissions Perspective**

There are three (3) main classes:

1. Owner: The person who created the file. Often referred to as **"user"**.

2. Group: A collection of users who share certain permissions for the file.

3. Others: Anyone else who has access to the computer but doesn't fall into the first two categories.


**The Role of Hyphens (-) in Permission Representation**

In the context of Linux file permissions, a hyphen doesn't actually represent a user class. Instead, it's used in the symbolic representation of permissions to show the absence of a permission.

For example, running **`ls latr`** command on the Linux terminal as shown below.


![sudo](./img/1.ls-latr-command.png)


* In the output above, some of the first character are **-** or **d**. The **d** means it's a directory, **-** means it's a file.

* The next three characters **(rwx)** show the permissions for the owner, **r** stands for **read**, **w** for **write**, and **x** for **execute**.

* if a permission is not granted, you will see a **-** in its place (e.g., r-x means read and execute permissions are granted, but write permission is not).

* The hyphen separates, owner, group, and others.

* The following three characters after the owner's permissions represent the group's permissions, using the same r, w, and x notation.

* The last three characters show the permissions for others.



**File Permission Commands**

To manage file permissions and ownership, Linux provides several commands.

**1. chmod command**

The **"chmod"** command allows you to modify file permissions. You can use both symbolic and numeric representations to assign permissions to the user, group, and others.

* For example, create an empty file using the **"touch"** command as shown below.

![sudo](./img/2.touch-script.png)


* Check the permission of the file using the **"ls latr"**.

* Update the permission so that all the user classes will have execute permission using the **chmod +x** command as shown below.


![sudo](./img/3.execute-script.png)


The above command uses the chmod command with **+x** option to grant execute permission to the file **"script.sh"**. The **"+x"** option adds the execute permissions to the existing permissions for all the user classes. The same command can be executed to achieve the same result using the numbers approach.

`chmod 755 script.sh`

To add execute permissions for all (user, group, others), you will add 1 to each of the three categories, resulting in 755.

* (4+2+1) = 7 for the user (read, write, and execute),

* (4+1) = 5 for the group (read and execute),

* (4+1) = 5 for others (read and execute).


* Another example is where the owner of a file is currently the one with full permissions to **note.txt** file. To allow group group members and others to read, write, and execute the file, change it to the **-rwxrwxrwx** permission type, whose numeric value is 777 as shown below.


![sudo](./img/4.chmod.png)



**2. chown command**

The **chown** command allows you to change the ownership of files, directories, or symbolic links to a specified username or group.

* For example, assuming there is a user on the server called **"john"**, a group on the server called **"developers"** and you want the owner of **"note.txt"** changed to **"john"**, and to also ensure that any user in the developer group has ownership of the file as well. The command would look like below;

![sudo](./img/5.chown.png)



**Superuser Privileges**

It is often necessary to become the superuser to perform important tasks in Linux. This program is called **"sudo"** (superuser) and can be used in those cases when you need to be the superuser for a small number of tasks.

* For example, to switch to the root user, simply run the command **`sudo -i`**. You can type **"exit"** to leave the shell.


![sudo](./img/6.sudo.png)


**User Management on Linux**

This involves doing systems administration tasks which include managing different users on the servers. It includes how to create a new user or group, modify their permissions, update passwords and such similar tasks.


**1. Creating a User**
To create a new user on ubuntu server, you can use the **"adduser"** command. Assuming the name of the user is joe, you can run the command **`sudo adduser joe`** as shown below.


![sudo](./img/7.add-user.png)


Running this command will prompt you to enter and confirm a password for the new user. You will also be asked to provide some additional information about the user, such as their full name and contact information. Once you provide the necessary details, the user account will be created, and a home directory will be automatically generated for the user.

The home directory represents a file system directory created in the name of the user. Such as **/home/joe**. This is where each user created on the server will store their respective data.


**i. Granting Administrative Privileges**

By default, newly created user accounts do not have administrative privileges. To grant administrative access to a user, you can add the user to the sudo group. Users in the sudo group can run commands with administrative privileges. To add **joe** user to the sudo group, run the command **`sudo usermod -aG sudo joe`**.

* usermod: This is a command that modifies user account properties.

* -aG: These are flags used with the usermod command.

  * -a stands for "apend" and is used to add the user to the specified group without removing them from other groups they amy already belong to.

  * -G stands for "supplementary groups" and it specifies the groups to which the user should be added or modified.
  
* In the given command, **"-aG sudo"** is used to add the user **"joe"** to the **sudo** group.

* The sudo group is typically associated with administrative or superuser privileges. By adding **"joe"** to the **"sudo"** group, the user gains the ability to execute commands with elevated privileges.



**ii. Tasks**

* Log out and log back in as the newly created user.

* Navigate to the **/home/joe** directory to explore what has been created as shown below.


![sudo](./img/8.su-joe.png)


**2. Modifying User Accounts**

To change the password for a user, use the **"passwd"** command followed by the username. For example, to change the password for **joe**, run the command **`sudo passwd joe`**. You will be prompted to enter and confirm the new password for the user as shown below.


![sudo](./img/9.change-passwd.png)


**Note:** The updated password was tested by logging on to the server, using the newly updated password.


**3. Creating a Group**
To create a new group, use the **"groupadd"** command. For example, to create a group named **"developers"**, use the command **`sudo groupadd developers`**.


**i. Adding Users to the Group**

Use the **"usermod"** command to add users to the group. For example, too add user **"joe"** to the **"jnrdevelopers"** group using the command as shown below.

    `sudo usermod -aG jnrdevelopers joe`

The **-aG** options append the "jnrdevelopers" group to the user's existing group memberships.


**ii. Verifying Group Memberships**

To confirm the group memberships for a specific user, use the **id** command. For example, to check the group memberships for the user **"joe"**. This command displays information about the user **"joe"**, including the groups they belong to, such as **"jnrdevelopers"**.


![sudo](./img/10.add-group.png)


**4. Deleting a User**

For example, to delete a user **"joe"**, run the command below

`sudo userdel joe`


**Ensuring Proper Group Permissions**

Groups in Linux are often used to manage permissions for files and directories. These ensure that the relevant files or directories have the appropriate group ownership and permissions. For example, to grant the **"developers"** group ownership of a directory. This can be achieved using the command below.

`sudo chown :developers /home/ubuntu/Documents`

And to grant read and write permissions to the group, run the command below.

`sudo chmod g+rw /home/ubuntu/Documents`


![sudo](./img/11.grant-wr.png)



**Side Hustle Task**

* Create a group on the server and name it **"devops"**.

* Create 5 users **("mary". "mohammed", "ravi", "tunji", "sofia")**, and ensure each user belong to the devops group.

* Create a folder for each user in the **"/home"** directory. For example **"/home/mary"**.

* Ensure that the group ownership of each created folder belongs to **"devops"**.



**For user "mary"**

The image below shows how both the group **"devops"** and the user **"mary"** were created, using individual Linux command. A folder (directory) named **"Downloads"** was created using the **"mkdir"** command. 

Using the **"cd"** command, I was able to navigate to the **"/home/mary"** directory and the **"su"** command was used to switch between users. I also ensured that the directory created **(Downloads)** belonged to the group ownership of **(devops)**.

![sudo](./img/12.mary.png)

![sudo](./img/18.mary2.png)



**For user "mohammed"**

The image below shows how the user **"mohammed"** was created, using Linux command. A folder (directory) named **"Documents"** was created using the **"mkdir"** command. 

Using the **"cd"** command, I was able to navigate to the **"/home/mohammed"** directory and the **"su"** command was used to switch between users. I also ensured that the directory created **(Documents)** belonged to the group ownership of **(devops)**.


![sudo](./img/13.mohammed.png)

![sudo](./img/17.mohammed2.png)



**For user "ravi"**

The image below shows how the user **"ravi"** was created, using Linux command. A folder (directory) named **"file-manager"** was created using the **"mkdir"** command. 

Using the **"cd"** command, I was able to navigate to the **"/home/ravi"** directory and the **"su"** command was used to switch between users. I also ensured that the directory created **(file-manager)** belonged to the group ownership of **(devops)**.


![sudo](./img/14.ravi.png)



**For user "tunji"**

The image below shows how the user **"tunji"** was created, using Linux command. A folder (directory) named **"Deskstop"** was created using the **"mkdir"** command. 

Using the **"cd"** command, I was able to navigate to the **"/home/tunji"** directory and the **"su"** command was used to switch between users. I also ensured that the directory created **(Desktop)** belonged to the group ownership of **(devops)**.


![sudo](./img/15.tunji.png)



**For user "sofia"**

The image below shows how the user **"sofia"** was created, using Linux command. A folder (directory) named **"Department"** was created using the **"mkdir"** command. 

Using the **"cd"** command, I was able to navigate to the **"/home/sofia"** directory and the **"su"** command was used to switch between users. I also ensured that the directory created **(Department)** belonged to the group ownership of **(devops)**.


![sudo](./img/16.sofia.png)



Below image is the summary of all the 5 users and using the command **"id username"** to ascertain that they were all added to the **"devops"** group. It was also confirmed that the group ownership of each directory created by each user, belongs to the **"devops"** group.


![sudo](./img/19.summary.png)



