# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### **users**

* POST /api/users - sign up

### **session**

* POST /api/session - log in
* DELETE /api/session - log out

### **questions**

* GET /api/questions - returns relevant questions (filtered by data/params)
* GET /api/questions/:id - returns question
* POST /api/questions - creates a question
* PATCH /api/questions/:id - edit a question
* DELETE /api/questions/:id - remove a question

### **answers**

* POST /api/answers - creates a answer
* PATCH /api/answers/:id - edit a answer
* DELETE /api/answers/:id - remove a answer

### **upvotes**

* POST /api/upvotes - creates a upvote
* DELETE /api/upvotes/:id - remove a upvote

### **downvotes**

* POST /api/downvotes - creates a downvote
* DELETE /api/downvote/:id - remove a downvote