# Bronco Hot Takes

A full-stack campus discussion platform where Cal Poly Pomona students can anonymously share opinions, vote on posts, and discuss campus life.

[Live Demo](https://broncohottakes.onrender.com) · [GitHub Repository](https://github.com/guzmanthegreat/bronco-hot-takes)

## What We Built

Bronco Hot Takes gives students a space to share anonymous opinions about campus life and participate in community discussions.

The platform currently includes:

- Anonymous hot-take posts
- Voting and discussion features
- User profiles
- Post detail pages
- Login and signup pages
- Responsive navigation
- Custom 404 and error handling
- A deployed production environment

## Tech Stack

React · JavaScript · Vite · Firebase · Node.js · Render · GitHub

## Screenshots

### Home Feed

![Home feed](docs/screenshots/home-feed.png)

### Create a Post

![Create post page](docs/screenshots/create-post.png)

## Contributors

- Josh Guzman
- Miranda Rendon
- Trung Tran
- Tiffany Dinh
- Danica Jacutin
- Eulalia Pedro Andres

## How We Worked

This project was developed collaboratively by a six-person team. We used GitHub Projects to organize tasks, feature branches to isolate changes, and pull requests for code review and testing.

Our development process included:

- Assigning and tracking tasks through GitHub Projects
- Moving tasks through In Progress, Blocked, and Done stages
- Creating focused branches for individual features
- Testing changes locally before opening pull requests
- Reviewing and testing pull requests with teammates
- Keeping commits and changes focused on specific tasks
- Connecting related pull requests and project tasks when possible

## Project Structure

The main application routes include:

| Route              | Purpose       |
| ------------------ | ------------- |
| `/`                | Home feed     |
| `/login`           | Login page    |
| `/signup`          | Signup page   |
| `/new`             | Create a post |
| `/post/:id`        | Post details  |
| `/profile/:userId` | User posts    |
| Any other route    | 404 page      |

## Running Locally

This project requires Node 20.19 or later. Node 22 is recommended.

```sh
npm install
cp .env.example .env
npm run dev
```

The application will run locally at:

```text
http://localhost:5173
```

## Task-to-File Map

| Task                   | Files                                                           |
| ---------------------- | --------------------------------------------------------------- |
| Login page             | `src/pages/Login.jsx`                                           |
| Signup page            | `src/pages/Signup.jsx`                                          |
| Feed page              | `src/pages/Home.jsx`, `src/utils/sampleData.js`                 |
| Post card              | `src/components/PostCard.jsx`, `src/components/VoteButtons.jsx` |
| Create-post form       | `src/pages/NewPost.jsx`                                         |
| Post detail page       | `src/pages/PostDetail.jsx`                                      |
| Reply components       | `src/components/ReplyForm.jsx`, `src/components/ReplyList.jsx`  |
| Navbar user menu       | `src/components/Navbar.jsx`, `src/context/AuthContext.jsx`      |
| 404 and error boundary | `src/pages/NotFound.jsx`, `src/components/ErrorBoundary.jsx`    |

## Project Goal

The first complete user flow is:

**Sign up → log in → create a post → save it → refresh → see it in the feed**
