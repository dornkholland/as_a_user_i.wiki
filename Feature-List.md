# MVP Feature List
Here, we outline the required features for *as a user, i...* to be considered a minimum viable product.

## 1. Hosting on Heroku
- Web Application hosted solely on live link that never sleeps

## 2. Signup, login, demo login 
- Users can sign up and create an account
- Users can log in to an existing account
- Users can log in easily with a demo login feature
- Authentication will be done via JWT token and users will be redirected to dashboard if still logged in

## 3. Landing Page
- Upon visiting the home page, users will be visited with the landing page for the website.
- This page will be minimalistic and users can redirect to login, signup, or demo login.

## 4. Projects Dashboard and Individual Project Page (IPP)
- After logging in, users will be redirected to the projects dashboard.
  - This page will be fairly simple showing all of the projects of the current user.
- User will then be able to click on a project will be taken to that IPP.
  - IPP will consist of a navbar, sidebar, and main workarea.
  - Navbar will consist of logo, current project, dev info and button to redirect to dashboard.
  - Sidebar will consist of different windows that can be opened up in the main workarea.

## 5. Stories
- On an individual projects page, if a window is open, all the stories can be seen in that window that are associated with that window.
- The stories will be collapsed, but can be maximized to see all details
- A story lives in a single window, and moving it from that window to another window will remove it from the previous winwo

## 6. Windows
- Default windows will be backlog, icebox, done.
- One window can have many stories
- Windows can be opened with the sidebar 

## 7. Comments
- Stories can be commented on by any logged in user

## 8. Drag and drop prioritization
- Stories can be drag and dropped from one window to another.
- Windows can be drag and dropped to change order.

