# Workflow Management System
This system allows you to manage your workflows

## Welcome page
The system is password-protected.

![password](https://user-images.githubusercontent.com/18742814/27049243-93fa5a42-4fa6-11e7-87b8-4b784eaf9a71.png)

A system of username and password can be added for further security.

## Homepage
The homepage displays a summary about the latest tasks and comments of specific tasks as well as a summary of the status of the tasks and the people involved.

![homepage](https://user-images.githubusercontent.com/18742814/27049310-dbb5c5d8-4fa6-11e7-8300-0e19165ec65b.png)

Clicking on the the task management button will show the task management page.<br>
![task-mgt](https://user-images.githubusercontent.com/18742814/27049572-a456bd58-4fa7-11e7-9d2d-6dd554d08aef.png)

## Workflow Management Page
The workflow management page allows you to control your workflow.

![wfw-mgt](https://user-images.githubusercontent.com/18742814/27050867-eef53098-4fab-11e7-9f02-403089f95f4f.png)

The new task button allows you enter and assign a new task as well as upload all relevant files you want to add to the project.

### New task
![newtask](https://user-images.githubusercontent.com/18742814/27049944-cb2ed81a-4fa8-11e7-840a-ab2c2ca93b75.png)

The submission will add the task to the workflow management system with the "Registered" status.

![registered](https://user-images.githubusercontent.com/18742814/27050200-9652d262-4fa9-11e7-9da8-680b36490244.png)

The submission will also save your uploaded documents to a folder which has been previously set up. The system will automatically create a sub folder named after the task id (14 on the basis of the previous screenshot in order to have unique folder names).

### Chart
The chart button displays a timeline chart on a new page plus, at the bottom, the status summaries also shown in the homepage.

![timeline](https://user-images.githubusercontent.com/18742814/27050806-c0877fa4-4fab-11e7-87f3-f8604dd8945a.png)

### Search
The search button displays the search page which allows you to search by different parameters.

![search](https://user-images.githubusercontent.com/18742814/27050699-72336aa2-4fab-11e7-9918-f7d9c3144ea8.png)

### Employees
The employees button display the employees page where you manage your employees: register a new employee, change the name of an existing employee, delete an existing employee and see all the existing employees.

![employees](https://user-images.githubusercontent.com/18742814/27051018-7b479ebe-4fac-11e7-88f2-7e0d148a8616.png)

## Action buttons
The work management page displays three action buttons.

![action](https://user-images.githubusercontent.com/18742814/27055474-7e5e23a6-4fbc-11e7-9512-7022aaa50996.png)

The start button changes the status of the task from "Registered" to "Started" while the end button marks the status as "Finished". The update button opens a new window where you can update/change your task information.

![update](https://user-images.githubusercontent.com/18742814/27055792-7bb160a4-4fbd-11e7-9f58-1d111413fce5.png)

At the bottom of the page you can chat in real time with other people who are logged. Messages are also notified in the homepage under the last comments section.

![chat](https://user-images.githubusercontent.com/18742814/27055799-8199f382-4fbd-11e7-9851-7334cc9c3bab.png)

## Further Features
Every page has the homepage and logout buttons and also shows the username of the person logged.

![features](https://user-images.githubusercontent.com/18742814/27051125-e42af1ce-4fac-11e7-860f-1e3619ef6d12.png)

## Future Development
The system is not completed yet. Further elements must added such as:
* In the search section a control system must be added to make sure that the end date is equal to or after the start date
* The current date format (yyyy-mm-dd), which has been imported from MySQL, must be converted to the UK format (dd-mm-yyyy)
* Improve the overall graphics of the application

These aspects will be addressed in the next few days and please create an issue if you want to submit bugs or any other aspect you would like to be improved.