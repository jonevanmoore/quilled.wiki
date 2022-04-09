# Users

### _Unregistered users can signup for an account _
* POST /signup

### Registered users can login
* POST /login

### Logged in users can logout
* POST /logout

# Notes

### Users can create, view, edit, and delete notes
* GET /api/users/:userId/notes/:noteId
* POST /api/users/:userId/notes
* PUT /api/users/:userId/notes/:noteId
* DELETE /api/users/:userId/notes/:noteId

# Notebooks

### Users can create, view, edit, and delete notebooks
* GET /api/users/:userId/notebooks/:notebookId
* POST /api/users/:userId/notebooks
* PUT /api/users/:userId/notebooks/:notebookId
* DELETE /api/users/:userId/notebooks/:notebookId