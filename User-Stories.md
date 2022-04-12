
## Create Tasks:
> 
 As a logged in user, I want to be able to create new tasks.
  > **When I'm on the /app page:**
  > * I can write new tasks.
  >   * So that I can add new tasks so I can remember what things I have to do
  > * I can write a title for the new tasks
  >   * So I can easily see what I have to do
  > * I can write a description for the new tasks
  >   * So I can remember the specifics of that task that I have to do

## Viewing Tasks
>
 As a logged in user, I want to be able to view my tasks.
  > **When I'm on the /app page:**
  > * I can view all tasks I have to do today.
  >   * So that I can know what I have to do.
  > * I can view the task title and details
  >   * So that I can quickly see what the task is. 
  >   * With one click a modal pops up with all the details of the task
>
 As a logged in user, I want to be able to view a specific task and all its specific information such as due date, labels, priority level.
  > **When I'm on the /app/task/:id page:**
  > * I can view the content of the task, as well as the associated information
  >   * So that I can see the specifics of the task in a more detailed form
  >   * from here I can update/delete some of those specifics
>
## Updating Tasks
 As a logged in user, I want to be able to edit my tasks by clicking an Edit button associated with the task.
  > **When I'm on the /app or /app/task/:id pages:**
  > * I can click "Edit" to make permanent changes to tasks I have posted.
  >   * So that I can fix any errors I make or provide new information in the details of a task.
  > * I can click a button to mark the task complete and the task will disappear
  >  * **dynamically, no modal
>
## Deleting Tasks
 As a logged in user, I want to be able to delete my tasks by clicking a Delete button associated with the specific task.
 > **When I'm on the /app or /app/task/:id pages:**
 > * I can click "Delete" to permanently delete a tasks I have posted.
 > * **dynamically, no modal
 >   * So that if I no longer want the tasks to be posted it can be removed 


***

## Creating Projects:
>
 As a logged in user, I want to be able add projects
 > **When I'm on a /app/new page:**
 > * I can create a new project by clicking a button in the sidebar and a modal will pop up with the form
 >   * So I can categorize all my tasks
 > * I can hit a button to cancel if I've decided to not add a project.
 >   * So I don't have to be forced to reload the page.


## Viewing Projects:
>
 As a logged in user I want to be able to view my projects in the sidebar
 > **when I'm on the /app or /project/:id page:**
 > * I can see what specific tasks need to be done for that project
 > * I can then click on each individual one to see its description
 >   * So I can remember the details of the task 
 > * Whatever I can do on the main page in terms of interacting with the tasks, I can also do here

## Editing Projects:
>
 As a logged in user I want to be able to edit the projects I have created
 > **When I'm on the /app or /project/:id page:**
 > * In the sidebar where the projects are located, hovering a specific project will render a more options button
 > * * Clicking edit project will make a modal with a form to edit the project information
 >   * So I can easily change information in the project when I need to


## Deleting Projects:
>
 As a logged in user I want to be able to delete any project I have previously created
 > **When I'm on the /app or /project/:id page, and have my annotation selected:**
 > * I can delete any of the tasks I have 
 >   * So I can not have it be viewed anymore if I don't need to remember that task anymore

***

