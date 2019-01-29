# Sample State

State for page showing a question and associated answers, comments, tags, and votes.

```js
{
  entities: {
    question: {
        id: 101,
        views: 994558,
        askerId: 1,
        tagIds: [10, 20, 30, 40],
        commentIds: [1],
        voteIds: [1],
        title: "What does \"use strict\" do in JavaScript, and what is the reasoning behind it?",
        body: "Recently, I ran some of my JavaScript code through Crockford's JSLint, and it gave the following error: Problem at line 1 character 1: Missing \"use strict\" statement. Doing some searching, I realized that some people add \"use strict\"; into their JavaScript code. Once I added the statement, the error stopped appearing. Unfortunately, Google did not reveal much of the history behind this string statement. Certainly it must have something to do with how the JavaScript is interpreted by the browser, but I have no idea what the effect would be. So what is \"use strict\"; all about, what does it imply, and is it still relevant? Do any of the current browsers respond to the \"use strict\"; string or is it for future use?",
        createdAt: "Aug 26 '09 at 16:10",
        updatedAt: "Jan 23 '17 at 1:30"
    },
    answers: {
      11: {
        id: 11,      
        answererId: 2,
        questionId: 101,
        accepted: true,
        commentIds: [2],
        voteIds: [2],
        questions
        body: "Strict Mode is a new feature in ECMAScript 5 that allows you to place a program, or a function, in a \"strict\" operating context. This strict context prevents certain actions from being taken and throws more exceptions.",
        createdAt: "Aug 26 '09 at 16:15",
        updatedAt: "Oct 2 '18 at 0:38"        
      },
      12: {
        id: 12,      
        answererId: 3,
        questionId: 101,
        accepted: false,
        body: "If you use a browser released in the last year or so then it most likely supports JavaScript Strict mode. Only older browsers around before ECMAScript 5 became the current standard don't support it. The quotes around the command make sure that the code will still work in older browsers as well (although the things that generate a syntax error in strict mode will generally just cause the script to malfunction in some hard to detect way in those older browsers).",
        createdAt: "Aug 26 '09 at 16:15",
        updatedAt: "Oct 2 '18 at 0:38"        
      }
    },
    users: {
      1: {
        id: 1,
        displayName: "Curious George"
        email: "questionasker@example.com",
        reputation: 100                 
      },
      2: {
        id: 2,
        displayName: "Gandalf"
        email: "foolishwizard@example.com",
        reputation: 3000                      
        
      },
      3: {
        id: 3,
        displayName: "hal9000",
        email: "justcallmehal@example.com,
        reputation: 1850        
      },
      4: {
        id: 3,
        displayName: "Code Cranker",
        email: "crankycoder@example.com,
        reputation: 1850        
      },
    },
    comments: {
      1: {
        id: 1,
        commentableId: 101,
        commentableType: "QUESTION",
        commenterId: 2,
        body: "I have this question, too!",
        updatedAt: "Mar 4 '10 at 21:54"
      },
      2: {
        id: 2,
        commentableId: 11,
        commentableType: "ANSWER",
        commenterId: 3,
        body: "Changing the default after so many years ? Too late for that : it would break so many existing sites/scripts/applications... The only possible thing is to help make things better, for the future.",
        updatedAt: "Mar 4 '10 at 21:54"
      }
    },
    votes: {
      1: {
        id: 1,
        votableId: 101,
        votableType: "QUESTION",
        voterId: 1,
        voteType: "UP",
      },
      2: {
        id: 1,
        votableId: "11",
        votableType: "ANSWER",
        voterId: 4,
        voteType: "DOWN",
      }
    },
    // taggings: {
    //   1: {
    //     id: 1,
    //     tagId: 10,
    //     questionId: 101
    //   },
    //   2: {
    //     id: 2,
    //     tagId: 20,
    //     questionId: 101
    //   },
    //   3: {
    //     id: 3,
    //     tagId: 30,
    //     questionId: 101
    //   },
    //   4: {
    //     id: 4,
    //     tagId: 40,
    //     questionId: 101
    //   },
    //   5: {
    //     id: 5,
    //     tagId: 50,
    //     questionId: 101
    //   },
    // },
    tags: {
      10: {
        id: 10,
        name: "javascript"
      },
      20: {
        id: 20,
        name: "syntax"
      },
      30: {
        id: 30,
        name: "jslint",      
      },
      40: {
        id: 40,
        name: "use-strict"
      }
    }
  },
  ui: {
    loading: true
  },
  errors: {
    login: ["Incorrect username/password combination"],
    blankQuestionTitle: ["Question title cannot be blank"],
    blankQuestionBody: ["Question title cannot be blank"],
    blankAnswerBody: ["Answer body cannot be blank"],
    blankCommentBody: ["Comment body cannot be blank"],
    onlyOneVote: ["Can only vote once per question, answer, or comment"]
  },
  session: { currentUserId: 4 }
}
```