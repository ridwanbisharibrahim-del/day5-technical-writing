# Day 5 Assignment - Technical Writing
**Name:** Ridwan Bashir

## A) User Manual Procedure
### How to Set Up a GitHub Repository and Make Your First Commit
This procedure explains how to create a repository on GitHub and upload your first file. It is for a first-semester student who has never used GitHub.

**Prerequisites:**
- A computer with internet access
- A free GitHub account
- Git installed on your computer
- A file to upload, for example README.md

**Procedure:**
1. Go to github.com and sign in. Expected result: Your home page opens.
2. Click the + icon at the top right. Expected result: A menu appears.
3. Click "New repository". Expected result: The create page opens.
4. Type a name, for example "my-first-repo". Expected result: A green tick appears.
5. Select "Public". Expected result: Public is selected.
6. Click "Create repository". Expected result: Your repository page opens.
7. Open your project folder. Expected result: The folder opens.
8. Right-click and select "Open in Terminal". Expected result: A terminal opens.
9. Type git init and press Enter. Expected result: "Initialized empty Git repository" appears.
10. Type git add . and press Enter. Expected result: Files are ready to be saved.
11. Type git commit -m "First commit" and press Enter. Expected result: Files changed message appears.
12. Copy the push commands from GitHub, paste them in the terminal, and press Enter. Expected result: Files upload to GitHub.
13. Refresh the repository page. Expected result: Your file appears.

**Screenshot Description:**
[Screenshot: The GitHub "Create a new repository" page showing the name "my-first-repo", Public selected, and the green "Create repository" button.]

**Troubleshooting:**
Problem: git commit shows "Please tell me who you are."
Solution: Run git config --global user.name "Ridwan Bashir" and git config --global user.email "you@example.com", then repeat step 11.

## B) API Reference Entry
### Create a Task
**Endpoint:** POST /api/v1/projects/{projectId}/tasks
**Description:** Creates a new task inside an existing project. Only a logged-in project member can use this endpoint. The new task is returned with status "pending".

**Path Parameters:**
- projectId (string, required): The ID of the project. Example: proj_1024

**Query Parameters:** None.

**Request Headers:**
- Authorization (required): Bearer token. Example: Authorization: Bearer eyJhbGciOi...
- Content-Type (required): Must be application/json.

**Request Body Parameters:**
- title (string, required): Name of the task, maximum 100 characters.
- description (string, optional): Extra details about the task.
- assigneeId (string, required): ID of the user who will do the task.
- dueDate (string, required): Due date in YYYY-MM-DD format, not in the past.
- priority (string, required): Must be "low", "medium", or "high".

**Example Request:**
POST /api/v1/projects/proj_1024/tasks
{
  "title": "Design the login page",
  "description": "Create a login page with email and password fields.",
  "assigneeId": "user_2048",
  "dueDate": "2026-01-15",
  "priority": "high"
}

**Example Response (201 Created):**
{
  "id": "task_4096",
  "projectId": "proj_1024",
  "title": "Design the login page",
  "assigneeId": "user_2048",
  "dueDate": "2026-01-15",
  "priority": "high",
  "status": "pending",
  "createdAt": "2025-12-28T09:30:00Z"
}

**HTTP Response Codes:**
- 201 Created: Task created successfully.
- 400 Bad Request: A required field is missing or invalid.
- 401 Unauthorized: Token is missing or invalid.
- 403 Forbidden: User is not a member of the project.
- 404 Not Found: Project or assignee does not exist.
- 500 Internal Server Error: Server error, try again later.
