# Users

| column name     | data type     | details                    |
| -------------   |:-------------:| -------------------------  |
| id              | integer       | not null, primary key      |
| username        | string        | not null, indexed, unique  |
| email           | string        | not null, indexed, unique  |
| password_digest | string        | not null                   |
| session_token   | string        | not null, indexed, unique  |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

# Questions

| column name     | data type     | details                         |
| -------------   |:-------------:| -------------------------       |
| id              | integer       | not null, primary key           |
| author_id       | integer       | not null, indexed, foreign key  |
| title           | string        | not null                        |
| body            | text          | not null                        |
| created_at      | datetime      | not null                        |
| updated_at      | datetime      | not null                        |

* author_id references users
* index on author_id

# Answers

| column name     | data type     | details                         |
| -------------   |:-------------:| -------------------------       |
| id              | integer       | not null, primary key           |
| user_id         | integer       | not null, indexed, foreign key  |
| body            | text          | not null                        |
| answer_id       | integer       | not null, indexed, foreign key  |
| question_id     | integer       | not null, indexed, foreign key  |
| created_at      | datetime      | not null                        |
| updated_at      | datetime      | not null                        |

* user_id references users
* question_id references questions
* answer_id references answers
* index on user_id
* index on question_id
* index on answer_id

# Upvotes

| column name     | data type     | details                         |
| -------------   |:-------------:| -------------------------       |
| id              | integer       | not null, primary key           |
| user_id         | integer       | not null, indexed, foreign key  |
| answer_id       | integer       | not null, indexed, foreign key  |
| created_at      | datetime      | not null                        |
| updated_at      | datetime      | not null                        |

* user_id references users
* answer_id references answers
* index on user_id
* index on [:answer_id, :user_id], unique: true

// We don't need a separate index for answer_id or user_id because the first index adds it for us.

# Downvotes

| column name     | data type     | details                         |
| -------------   |:-------------:| -------------------------       |
| id              | integer       | not null, primary key           |
| user_id         | integer       | not null, indexed, foreign key  |
| answer_id       | integer       | not null, indexed, foreign key  |
| created_at      | datetime      | not null                        |
| updated_at      | datetime      | not null                        |

* user_id references users
* answer_id references answers
* index on user_id
* index on [:answer_id, :user_id], unique: true

// We don't need a separate index for answer_id or user_id because the first index adds it for us.

```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "tonny",
        email: "tonny@gamil.com",
        askedQuestionIds: [1, 3], 
        providedAnswerIds: [2, 3],       
      },
      2: {
        id: 2,
        username: "jason",
        email: "jason@gmail.com",
        askedQuestionIds: [2, 4], 
        providedAnswerIds: [1, 4],
      }
    },
    questions: {
      1: {
        id: 1,
        title: "ruby",
        body: "How to iterate in ruby",
        author_id:1
        answerIds: [8, 9],       
      },
      2: {
        id: 2,
        title: "javascript",
        body: "How to create a class in javascript",
        author_id:2
        answerIds: [10, 11],       
      }
     },
     answers: {
       1: {
         id: 1,
         userId: 1,
         body: "Could use a hash to solve it",
         answerIds: [22], 
         questionIds: [25],       
       },
       2: {
         id: 2,
         userId: 2,
         body: "The time complexity is O(n)",
         answerIds: [30,35], 
         questionIds: [40,44],
       }
    },
    upvotes: {
      1: {
        id: 1,
        answerId: 50,      
      },
      2: {
        id: 2,
        answerId: 52,         
      }
    },
    downvotes: {
      1: {
        id: 1,
        answerId: 60,      
      },
      2: {
        id: 2,
        answerId: 57,         
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question body cannot be blank", "Title cannot be blank"],
    answerForm: ["Answer body cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```





 