# App - WeMeet
Requires Android API level 27 or lower.

## Team structure and roles

### Roles
1. Zheng Huang, u6134872: team leader
2. Yuchen Zhang, u5899265: visual designer
3. Zihang Wei, u6123487: facilitator
4. Danhui Zhang, u6933360: member

### Task allocation
1. Zheng Huang: design data structure, firebase server
2. Yuchen Zhang: activities involving calendar operations
3. Zihang Wei: email functions and confirmation activity, worked on push notification
4. Danhui Zhang: new meeting activity


## App Overview

**WeMeet** is a meeting scheduling APP. It allows users to create meetings with multiple time slots. Meeting participants will receive notices through email, and will be able to submit their preferences on meeting time within the APP before the deadline.
Meeting Owners could manage the meeting by deciding the final meeting time or delete the meeting.
Multiple meetings are allowed to be scheduling at once.

**Create New Meeting**              |  **Choose participants**
:-------------------------:|:-------------------------:
![create new meeting](https://user-images.githubusercontent.com/44157061/89317275-7dbfad00-d6c0-11ea-9570-7252736cc695.png)  | ![participants](https://user-images.githubusercontent.com/44157061/89317346-9203aa00-d6c0-11ea-85b7-46da847faccf.png)



                         
 **Scheduling Multiple Meetings**            |  **Selected Timeslots will be marked as GREEN**
:-------------------------:|:-------------------------:
![scheduling1](https://user-images.githubusercontent.com/44157061/89317486-beb7c180-d6c0-11ea-8b9e-e22e2556a0b8.png)  |  ![scheduling2](https://user-images.githubusercontent.com/44157061/89317507-caa38380-d6c0-11ea-9db6-1b1827394ed5.png)



 **Confirm Meeting Time**      |  **Delete Meeting**
:-------------------------:|:-------------------------:
![confirm meeting](https://user-images.githubusercontent.com/44157061/89317545-d7c07280-d6c0-11ea-89b7-030a47e69f85.png)  |   ![delete meeting](https://user-images.githubusercontent.com/44157061/89317577-e6a72500-d6c0-11ea-8e28-065526ed4a3e.jpg)



## Flowchart
![FlowChart](https://user-images.githubusercontent.com/44157061/89317605-f0c92380-d6c0-11ea-91ae-3affbe5c94dd.png)
## Content Setting
- Meeting duration: int (minutes);
- Date: Datetime (Starting_time);
- Time Slots: list of Starting_time;
- Meeting Title: Str
- Tag: List of Str
- Meeting Description: Str
- Nominee: List of Users(Class Users: Name, email, ID)
- Deadline of response: YYYY-MM-DD-HH(0-24)
- Event/Notification ID: UUID
