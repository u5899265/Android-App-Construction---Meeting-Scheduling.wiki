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
![create new meeting](https://user-images.githubusercontent.com/44157061/89317275-7dbfad00-d6c0-11ea-9570-7252736cc695.png)  |  
![participants](https://user-images.githubusercontent.com/44157061/89317346-9203aa00-d6c0-11ea-85b7-46da847faccf.png)



                         
 **Scheduling Multiple Meetings**            |  **Selected Timeslots will be marked as GREEN**
:-------------------------:|:-------------------------:
![scheduling1](uploads/72424581f747d6f08785519f03a9aec7/scheduling1.png)  |  ![scheduling2](uploads/eac44c49bd768a401aa7ae7785bd81e3/scheduling2.png)



 **Confirm Meeting Time**      |  **Delete Meeting**
:-------------------------:|:-------------------------:
![confirm_meeting](uploads/32b02fccfefd2e4dc2c7d784e8264609/confirm_meeting.png)  |   ![delete_meeting](uploads/fba6c92c021220d149952df5cc8103c4/delete_meeting.jpg)



## Flowchart
![FlowChart](uploads/6c44bdb1f3163454097829fb24231534/FlowChart.png)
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
