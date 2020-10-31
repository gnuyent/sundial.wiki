# URL

All API endpoints are based off of `/api`. As in, if you access sundial via `http://localhost:8000`, the API root would be `http://localhost:8000/api`.

All other items build after this.

# Courses

**Endpoint:** `/course`

**HTTP Type:** `GET`

**Summary:** Gets all courses in the database.

**Parameters:**

Required: None

Optional: `unassigned` `schedule_number`

Courses are split into three categories:

* All courses
  * Every course in the database.
* Unassigned courses
  * Every unassigned course. Access using `/course/unassigned/`
* Specific courses
  * A single, specific course by schedule number. Access using `/course/{schedule_number}`

# Subject

**Endpoint:** `/subject`

**HTTP Type:** `GET`

**Summary:** Gets all courses matching a subject in the database.

**Parameters:**

Required: `subject`

Optional: None