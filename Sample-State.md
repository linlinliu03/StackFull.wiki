```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "tonny"      
      },
      2: {
        id: 2,
        username: "jason"
      }
    },
    questions: {
      1: {
        id: 1,
        title: "ruby",
        body: "How to iterate in ruby",
        userId:1,
        answerIds: [8, 9],       
      },
      2: {
        id: 2,
        title: "javascript",
        body: "How to create a class in javascript",
        userId:2,
        answerIds: [10, 11],       
      }
     },
     answers: {
       1: {
         id: 1,
         userId: 1,
         body: "Could use a hash to solve it",
         questionId: 25,
         upvoteIds: [2,5]
         downvoteIds: [6,9]       
       },
       2: {
         id: 2,
         userId: 2,
         body: "The time complexity is O(n)",
         questionId: 40,
         upvoteIds: [3,7]
         downvoteIds: [10,21] 
       }
    },
    upvotes: {
       1: {
          userId: 66,
          answerId: 89
        },
       2: {
          userId: 51,
          answerId: 72
        }
     },
     downvotes: {
       1: {
          userId: 90,
          answerId: 120
        },
       2: {
          userId: 103,
          answerId: 200
        }
     },
  },
  errors: {
     session: ["Incorrect username/password combination","Question body cannot be blank",Title cannot 
             be blank", "Answer body cannot be blank","Answer has already been taken"],
  },
  session: {
     id:2,
  }
}
```





 