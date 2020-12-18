# PlaceMint  
[Hosted App (https://mighty-fjord-37266.herokuapp.com/)](https://mighty-fjord-37266.herokuapp.com/)

Abstract | Introduction | Main | Technical Details | Conclusions and Further Work | References


## Abstract
PlaceMint is a MERNs stack, a web application designed and developed to connect current students with potential employers. Using a “dating” service metaphor, the site allows employers to create job listings that appear in the form of a dating app profile (such as on dating apps like Bumble). “Swiping” left or right, students turn down or accept potential offers, respectively. Likewise, student profiles appear to employers, and recruiters on the platform (as they would on a traditional dating site); “swiping” left, or right, employers turn down potential candidates for their job offers or show interest, respectively.

## Introduction
PlaceMint benefits both students and employers tremendously. Students gain valuable experience, mentorship, and often financial incentive while employers improve their existing resources in personnel, help staff with mentoring and management, and hire potential long-term employees. Searching for these internships can be an anxious time in a student’s life. Employers similarly can find it difficult to find qualified candidates to fill these internships. Students looking to engage in internships with potential employers can use our service to “match” to these opportunities. Employers and students will both register with our service and provide details of internship opportunities and student capabilities. Our matching algorithm then will provide strong candidates for employers and suggested internships for students to review in order to find the match possible.

**Contributions:**
> * **William**: Backend (Server architecture, authentication, email-verification, real-time database, database architecture), front-end App state management (redux middleware, redux action creators, redux reducers), front-end pages (login, signup, verification, user info collection, 404, HOC’s for main pages, and views)
> * **Rahin**: Front-end mobile design, initial matching algorithm implementation work, initial card implementation and design
> * **Francisco**: Front-end desktop design + mockups, including user settings page layout, color scheme throughout app, and assisted with the logo designn
> * **Atta**: Logo design, front-end, initial algorithm design, help with initial card implementation and design
> * **Boyeong**: Button activity loaders, page/view activity loaders

## Main
Students and recruiters can easily sign up to PlaceMint using their email addresses. Once they login to the site, they will be asked to fill out their profiles and then preferences on internships and candidates respectively. Students are required to answer questions about which school they attended, what their major is, and what their GPA is, and internships they are looking for, and recruiters require to answer about the internship details like a job description, salary, internship length. Next, the site will show the lists of the internships and candidates based on the preferences. Then, students and recruiters will select their choices by clicking the Like or Dislike buttons like dating application, Tinder. If both of them like each other, they can proceed with further steps like interviews, technical interviews, and etc.

What's really special about our project is that we are really filling a niche that the current job hunting space does not address. For a student graduating from school, looking for an internship may be the most stressful, anxiety-filled time where it may feel impossible finding a job suited for their needs. Our project absolutely addresses this issue in a way not currently seen in the space by giving students a simple and elegant platform to market themselves through our robust profile editing methods, and find catered and suitable internships through our intricate discover view. For an employer seeking talent coming out of school, it may be hard to find interested students because the only avenue currently is to wait for students to apply to them. Our project addresses this in a novel way by giving much more authority to the recruiters themselves by giving them agency. Recruiters can not only market their respective companies, but look for potential interns by matching with them through our discover view available to them. Overall, we are providing the job finding sector an innovative tool to address the currently archaic system of student-employer internship matching.
## Technical Details
**Tech stack**: MERNs stack; MERNs being an acronym for MongoDB, ExpressJS, ReactJS, NodeJS, and socket.io.

**(M) MongoDB**: Mongodb was our choice of a database service, specifically MongoDB Atlas. With MongoDB atlas our data is structured as a relational database, allowing us to write data to our atlas cluster in forms of document objects, and read data from the database returned as JSON objects. 

Unlike traditional tabular database architectures like SQL implemented databases where cells in the table cannot be left un empty, and each row must intersect with a column, MongoDB atlas uses a relational database architecture where documents--which are your traditional table rows in a SQL database-- are stored in collections, which in a tabular database are the entire table. So instead of a table of users, where each row is a user, and columns properties of the user (name, email, password, favourite dish), in atlas, you’ll have a collection of users (probably titled ‘users’), which contains documents (as opposed to rows) of users, where each document is an object containing any some user’s data. Additionally, documents do not need to all contain the same key-value pairs. A single user document may resemble: 
> ` user11: { firstname: ‘Henry’, lastname: ‘Chamberlain’, gender: ‘sociopath’ } `

 while another user document in the same users collection will resemble:
 
> `user225: { firstname: ‘Liam’, gender: ‘blues fan’, sport: ‘rugby’ }`

For our particular usage, we have the collections: **User** (where all the registered, and email verified user documents are saved), **Job** (where employer listed jobs are saved),  **MatchProfile** (where the matching preference data for student, and employer users reside), **Match** (upon a match between employer and student, the match details are stored in this collection), and **Convo** (where the conversation data between a student, and and employer or recruiter is stored upon a match).

Some benefits of using a relational database like MongoDB are:

* **Easy access**: MongoDB handles the majority of the complex database operations such as sharding, modeling, cleaning duplicates, mapping, etc. This allows usage of a powerful cluster to be reduced to mere usage of MongoDB's library functions (or some framework like mongoose’s) to connect, read, and write data to the database.

* **Schema design, and modelling**: Although MongoDB our atlas database is relational, and uses a document based models, we can still specify some key-value pairs each document should or should not have. Take this snippet of our user schema for instance:

```js
const GeneralUser = new Schema({
    firstname: {type: String, required: true},
    lastname: {type: String, required: true},
    email: {type: String, requried: true},
    isActive: {type: Boolean, default: false},
    password: {type: String, required: true},
    isVerified: {type: Boolean, default: false}
})
```
where we specified that each user document is required to have a firstname, lastname, password, and email, but logistical data like `isActive`, and `isVerified` which aren't user inputs, but are still needed in the database, are set to false, to prevent any errors when new users are pushed to the database without those key-value pairs present.

Schema design also allows us to differentiate different types of data under the same collection. Take our User schema for instance. We have 3 different types of users: Student, Employer, Recruiter. Each are required to provide a firstname, lastname, email, and password. To avoid repeating this data in 4 different schemas (for the User schema, Student, Recruiter, and Employer), and in-fact creating 4 different collections, we put the data common to all types of users in the User schema, and make the Student, Employer, and Recruiter inherit that data, in a sort of OOP way. This avoids double work, and also, consolidates all types of users, under the same User Schema, while allowing us to still be able to differentiate between types of Users in the same collection.

**(E) ExpressJS**: We used ExpressJS as a minimal and flexible Node.js back-end web application framework that provides a robust set of features for our web and mobile versions of our application. The framework was essential for a myriad of HTTP utility methods and middleware for creating a robust API. Express provides a thin layer of fundamental web application features, without obscuring Node.js features that we were already familiar with. 

The server stipulating an event-driven principle is the core element of interworking between ExpressJS and NodeJS. It is characterized by the lack of the data blockage during processing any received request. Such operation is achieved due to the parallel processing of data to avoid delaying the data flow. Therefore, a bigger number of requests can be processed by NodeJS in a more efficient way.

Express is the basis for many popular web applications that want to be light and fast. It was great for our purposes because we only ever had to load packages and libraries that were necessary. This shrunk our application size dramatically while increasing efficiency of front-end and back-end communication. This is because many of the additional functionalities that Express brings are available as optional plug-ins. Many of the trickier situations when developing our API can be solved by the immense NPM packages that are designed specifically for ExpressJS.

Another reason we chose Express was because of the ease of debugging that the framework provides. We found errors quicker and faster specifically because of Express. This was in part due to the fact that both the front-end and back-end are written in javascript. Not having to switch back and forth between different code bases was probably the main reason we chose to use ExpressJS.

**(R) ReactJS**:  ReactJS is the declarative JavaScript framework that we used for creating the client-side front-end that you see when using the program. React allows us to build small but meticulously integrated chunks of re-usable code called Components. It then allows us to connect these components to the backend server and render them with the information needed to display. React is exceptionally good for building these interactive user interfaces and that is why we used it.

To make our application as intricate as we did, we needed to use a couple major libraries, redux and react-router. Redux is basically a library for managing and updating the application state using events called actions. We keep a centralized state called store that is used across our application and update it accordingly. For example, in our application, we can use it to hold the application state of the students: we would hold things like an array of students when loaded, a Boolean indicating whether the students have been loaded, and other various things that need to be tracked in the discover view, etc. The other part of our front-end that we used was the react router library. React router is a standard routing library that allows us to navigate our front-end user interface in sync with the URL. In our application, we can use it to determine what components would load based on what the URL we routed to. For example, if a student entered the BasicInfo page for the first time as opposed to a recruiter for instance, the page would route to the appropriate URL (…/student/basicInfo) and load the StudentBasic component. 


**(N) NodeJS**: We used NodeJS for a bulk of the backend server architecture. We used NodeJS for the routes, and also had crucial libraries that allowed us to listen to CRUD events (changes, insertions, deletions) in the database. Our entire worker bot that handles the CRON job handles it by using and listening for NodeJS events. 

We used [@sendgrid/mail](https://www.npmjs.com/package/@sendgrid/mail), which allowed us to send emails via Twilio's SendGrid v3 API, in conjunction with [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) for sending out verification emails and generating unique verification links for users. Jsonwebtoken allowed us to generate unique links for user verification as well as session tokens for once users are actually logged in. 

To handle user logins, we used [body-parser](https://www.npmjs.com/package/body-parser) and [passport](https://www.npmjs.com/package/passport) as middleware. Body-parser allowed us to parse user input in a fluid manner, to then be authenticated with passport. We stored hashed versions of user passports in our MongoDB database, and used [bcrypt](https://www.npmjs.com/package/bcrypt) for hashing those passwords. Bcrypt allows us to generate a salt and hash user passwords with that salt, as well as verify that an input password matches a hashed password from our database. 

As a finishing touch, we decided that users should be able to upload images onto their profiles, so we used [cloudinary](https://www.npmjs.com/package/cloudinary) to handle uploading local images. Cloudinary allows users to upload images and handles resizing and conversion of those images to fit with our card design.




## Related Work
* Jumpstart (jumpstart.me) | Career & Networking Platform 
  - PlaceMint is inspired by their layout - main page, list of profiles, presentation of details.
* Bumble (bumble.com) | Date, Meet, Network Better
  - PlaceMint is inspired by the card layouts and swiping mechanism
* Tinder (tinder.com) | Dating, Make Friends & Meet New People
  - PlaceMint is inspired by their like/dislike feature and chatting system once they matched.


## Conclusions and Further Work
PlaceMint team so far has implemented signup/login, email verification, general profile, preference setting, and matching results. The site is deployed on the web, but not yet stabilized. There are many possibilities we can improve for better user experiences. We are going to keep working on matching algorithms and UI/UX, so users can have finer results with a smooth interface.


## References
[PlaDat: Placement Dating for Students](https://docs.google.com/document/d/1tnZtSI8ZqtNjZnplGvwfXdsbQRj0LkFCUlazZ7Jxr5M/edit#heading=h.q09w7ntvx22x) | Original Project Proposal


