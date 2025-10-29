# swe-sr-1-2


## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

You are building an app and have to store data about user profiles. Each user profile is represented by an Object with an `id`, `username` and `password`. Below you will find two ways of grouping together these user objects, an array of objects and an object of objects:
```js
const usersArray = [
  {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]

const usersObject = [
  Spongebob: {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  Squidward: {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  Patrick: {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]
```

Compare and contrast these two options. Which would _you_ choose and why? What are the tradeoffs of each container? Consider how the container you choose makes it easy / difficult to find a user, to iterate through the users, etc...

## Response

#### Objects vs Arrays: Compare and Contrast
**Objects** and **Arrays** are some of the main ways data can be stored in JavaScript. These data types allow us to then access this data later on. Yet, there is some differences between the two. 

Objects, as shown in the example, can be declared with **variables**. In our ```usersObject```, we can see that each individual object, our users, has a name attached. In other terms, each object has a *key* connected to it which holds the value or data of that specific ```user``` object. This is important to note because consider the situation where we would need to access the information of a specific user but do not remember the ```id``` inside said ```user``` object. Using an object to store our ```user``` objects will allow to very easily access certain users using either **dot notation** or **bracket notation** to refer to the name of each user object. 

On the other hand, arrays lack that ability to name each peice of data inside it. Instead, we would either need to know the **index** of that ```user``` object or find it. What arrays makes up for though, is having simplicity and order. In objects, the order of the data held inside of it has no specific order. This is not in the case for arrays, though. The *order of data inside an array matters*, so arrays are extremely fit for organizing data. For example, if we had to have our users organized by the date their account was created, an array will hold that specific order inputted no matter what. Additionally, while arrays can not have keys or names for each object, the lack of names will keep things simple. Organization is important in programming, after all.
#### Objects vs Arrays: What to Choose
In my opinion, for this specific situation I would choose storing each ```user``` object inside of an object. As mentioned previously, having key value pairs for each ```user``` would give us more options to access our ```user``` objects. Even if it increases the complexity of the program, it will be worth it for the more information.






