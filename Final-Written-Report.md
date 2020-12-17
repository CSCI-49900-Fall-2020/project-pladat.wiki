# PlaceMint  
Abstract | Introduction | Main | Technical Details | Conclusions and Further Work | References


## Abstract
**PlaceMint** is a database-driven, mobile-friendly web application to connect paid internship students with potential employers. Using a "dating" service metaphor, the site allows employers to post details of available internships and students to apply for internships.


## Introduction
**PlaceMint** benefits both students and employers tremendously. Students gain valuable experience, mentorship, and often financial incentive while employers improve their existing resources in personnel, help staff with mentoring and management, and hire potential long-term employees. Searching for these internships can be an anxious time in a student's life. Employers similarly can find it difficult to find qualified candidates to fill these internships. Students looking to engage in internships with potential employers can use our service to "match" to these opportunities. Employers and students will both register with our service and provide details of internship opportunities and student capabilities. Our matching algorithm then will provide strong candidates for employers and suggested internships for students to review in order to find the match possible.

**Contributions:**
> * William: Backend (Server architecture, authentication, email-verification, real-time database, database architecture), front-end App state management (redux middleware, redux action creators, redux reducers), front-end pages (login, signup, verification, user info collection, 404, HOC’s for main pages, and views)
> * Rahin: Front-end mobile design, initial matching algorithm implementation work, initial card implementation and design
> * Francisco: Wireframing app look, front-end
> * Atta: Logo design, front-end
> * Boyeong: Button activity loaders, page/view activity loaders

## Main
Students and recruiters can easily sign up to PlaceMint using their email addresses. Once they login to the site, the site will ask them to fill out their brief profiles and then preferences on internships and candidates respectively. Students require to answer about their school, major, GPA, and internships they are looking for and recruiters require to answer about the internship details like a job description, salary, internship length. Next, the site will show the lists of the internships and candidates based on the preferences. Then, students and recruiters will select their choices by clicking the Like or Dislike buttons like dating application, Tinder. If both of them like each other, they can proceed with further steps like interviews, technical interviews, and etc. 

* Design a Logo
* Implement Login/Signup with Email Verification
* Implement Student Profile Page
* Implement Employer Profile Page
* Implement Student - Recruiter Matching Algorithm using CRON Job
* Implement Media for Main, Login/Signup, 404 Error Pages
* Implement Media Queries for Mobile View
* Implement Activity Loaders for Buttons and Pages


## Technical Details



## Related Work
* Jumpstart (jumpstart.me) | Career & Networking Platform 
  - PlaceMint is inspired by their layout - main page, list of profiles, presentation of details.

* Bumble (bumble.com) | Date, Meet, Network Better
* Tinder (tinder.com) | Dating, Make Friends & Meet New People
  - PlaceMint is inspired by their like/dislike feature and chatting system once they matched.


## Conclusions and Further Work
PlaceMint team so far has implemented signup/login, email verification, general profile, preference setting, and matching results. The site is deployed on the web, but not yet stabilized. There are many possibilities we can improve for better user experiences. We are going to keep working on matching algorithms and UI/UX, so users can have finer results with a smooth interface.


## References
[PlaDat: Placement Dating for Students](https://docs.google.com/document/d/1tnZtSI8ZqtNjZnplGvwfXdsbQRj0LkFCUlazZ7Jxr5M/edit#heading=h.q09w7ntvx22x) | Original Project Proposal


