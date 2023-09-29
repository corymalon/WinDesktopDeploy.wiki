# Introduction
This assumes you have already created and Windows Server 2022 instance. These steps will guide you through the initial configuration of WSUS for the purposes of using this repository.

# Configuring WSUS
1. Create a Folder named WSUS in the root of C:\
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/8bcdd49e-9cca-4853-87ba-fd8ecda515fb)

2. From Server Manager, select Manage -> Add Roles and Features
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/f8b41f09-73fa-4205-ad01-52948a94d88f)

3. Choose Next until you reach Server Roles
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/ec59ad0e-44dc-4f53-8748-2abf1537d9b3)

4. Select Windows Server Update Services and then Add Features
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/567d0311-532d-4e58-a9cb-fc552d6c5f62)

5. Choose Next until you reach Content and enter C:\WSUS
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/6558886c-0b2a-49ad-ba49-e7a262efed53)

6. Choose Next until you reach Confirmation and then choose Install
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/325657d9-766d-4a39-9137-2064669cc147)

7. Choose Close
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/0a2df3e7-77db-4c6a-b8c5-3e57e0c9000e)

8. In Server Manager choose the alert flag and then choose Launch Post-Installation tasks
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/c5ec7b73-fbd1-4832-b2a6-25c4a762f922)

9. Launch Windows Server Update Services from Start -> Windows Administrative Tools
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/d53b3568-c411-4b4f-a0b5-34767803130f)

10. Choose Next accepting defaults until you reach this page and choose Start Connecting
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/5740df2c-74f7-4fc5-bb26-076cf0ace42a)

11. Choose Next specify Languages that you might want, choose Next. For Products, in this use case we will leave all Windows checked, and additionally select Microsoft 365 Apps/Office 2019/Office LTSC
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/0545920a-8361-486d-9439-9551d3d216fd)

12. Choose Next and for this purpose we are going to select All Classifications
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/f59ea050-6ee5-43da-a4ce-caaa5b78dc5f)

13. Choose Next and then select your Sync Schedule
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/c815d8af-fa6b-46db-82ad-9e55d3e25224)

14. Choose Next, check Begin initial synchronization
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/b8c94822-2d48-4e07-8c80-34a90e8f0d00)

15. Choose Next and then Finish
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/0714ad64-72e3-472c-8ea3-729cad00d3ae)

16. Expand your Computer and select Synchronizations and you should see your first sync running
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/8dbf77de-31c2-4ddf-960d-a927fa230432)

17. Once the sync has finished Go to Options -> Automatic Approvals and enable the Default Automatic Approval Rule and then choose Run Rule
![image](https://github.com/corymalon/WinDesktopDeploy/assets/96668487/7ea75673-cf90-4562-be72-dfeac72f7374)


