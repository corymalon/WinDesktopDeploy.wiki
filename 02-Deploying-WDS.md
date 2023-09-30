# Introduction
This assumes you have already created and Windows Server 2022 instance. These steps will guide you through the initial configuration of WDS for the purposes of using this repository.

# Configuring WDS
1. From Server Manager, select Manage -> Add Roles and Features
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/8898603d-044a-4598-912c-9745e7c46472)

2. Choose Next until you reach Server Roles
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/b590291f-c5fa-4a79-afdb-4995edd4018c)

3. Select Windows Deployment Services and then Add Features
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/f62d5bd1-9c55-4a55-ac07-ca8da7868065)

4. Choose Next until you reach Confirmation and then choose Install
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/01d724ec-99f5-4c7e-bafa-72f5c822e987)

5. Launch Windows Server Update Services from Start -> Windows Administrative Tools. Expand Servers -> Right-Click on your server and choose Configure Server.
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/1fb39747-8e2e-476d-afe2-6663768adc7b)

