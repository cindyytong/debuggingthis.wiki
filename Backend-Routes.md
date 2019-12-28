# Backend Routes 

## `Users`
* `POST /api/users` - Sign up 
* `GET /api/users/:id` - Get a specific user's information on courses completed (Make singular resource)
* `DELETE /api/users` - Delete a user and its profile 
* `PATCH /api/users/:id` - Update user account information 

## `Profiles`
* `POST /api/profiles` - Sign up new user creates a profile 
* `GET /api/profiles/:id` - Get a specific user's profile
* `PATCH /api/users/:id` - Update user profile information 

## `Courses`
* `POST /api/courses` - Creates a course 
* `GET /api/courses` - Returns all courses
* `GET /api/courses` - Returns all courses(filter by `params(userId)`)
* `GET /api/courses` - Returns all courses (filter by `params(userId)` and `tags`)
* `DELETE /api/courses` - Remove a course
* `PATCH /api/courses/:id/` - Edit a course 

## `Lessons`
* `POST /api/lessons` - Creates a lesson 
* `GET /api/lessons` - Returns all lessons (filter by `params(courseId)`)
* `DELETE /api/lessons` - Remove a lesson
* `PATCH /api/lessons/:id/` - Edit a lesson 

## `Tags`
* `POST /api/tags` - Creates a tag
* `GET /api/tags` - Returns all tags
* `DELETE /api/tags` - Remove a tag
* `PATCH /api/tags/:id` - Edits a tag

## `Tags_joins`
* `POST /api/tags/:id/tags_joins` - Creates a tag for a course
* `GET /api/tags/:id/tags_joins` - Creates a tag for a course
* `DELETE /api/tags/:id/tags_joins` - Removes a tag for a course 

## `Completed_lesson`
* `POST /api/users/:id/completed_lessons` - Creates a completed lesson for a student
* `GET /api/users/:id/completed_lessons` - Returns completed lessons for a student 
