# PlaDat: Job(Paid Internship) Placement Dating 
September 4th, 2020



# Group Members
* William Darko
* Rahin Rahman
* Francisco Ruiz
* Atta Saleh
* Boyeong Yoon



# Introduction
Job placements for promising students benefit both students and employers tremendously. Students gain valuable experience, mentorship, and often financial incentive while employers improve their existing resources in personnel, help staff with mentoring and management, and hire potential long-term employees. Searching for these placements can be an anxious time in a student’s life. Employers similarly can find it difficult to find qualified candidates to fill these placements. Students looking to engage in placements with potential employers can use our service to “match” to these opportunities. Employers and students will both register with our service and provide details of placement opportunities and student capabilities. Our matching algorithm then will provide strong candidates for employers and suggested placements for students to review in order to find the match possible.



# List of features
* __Candidate like tab__: Allow employers to see candidates who “like” their opportunities 
<br><br>
* __Student like tab__: Allow students to see any candidates that “like” the resumes of prospective placements
<br><br>
* __Targeted follow up function__: Allow employers to highlights aspects and respond directly to interesting resume information or student interview prompts
<br><br>
* __Versatile file uploads__: Upload features for different file types of resumes, job descriptions, profile pictures, job site picture, employers may upload the video to display workplace culture in action
<br><br>
* __Student profile page prompts__: Common interview questions can be published as prompts on a students page where they can showcase their answers to employers
<br><br>
* __Employer profile page prompts__: Employers can publish FAQ as prompts on their page to assist students in deciding if that particular work-place culture is for them
<br><br>
* __Premium Version for Students__: gives viewing access to internship salaries
<br><br>
* __Employer - Student matching algorithms__: rating system of both parties and max scores determine the compatibility of placement. Similar to the college admission process where different characteristics have different values of importance to either party



# Test Plan
Throughout the development of the app, we’ll conduct unit tests to ensure at the very least that our programmers are working as intended. These unit tests will heavily focus on making sure whatever matching algorithm we use matches employers to students as intended, and that our backend is secure, and provides reliable data, guiding the business logic on the frontend.
<br><br> (Added on September 15, 2020) <br>
Fill the database with dummy data to see if the matching algorithm is working as intended. As well as also test both the student view and employer view to ensure that everything is behaving as expected. Filling out employer prompts from a student perspective as well as testing Premium.
<br><br>
By creating full profiles for mock students and employers to test the profile pages and like tabs.
<br><br>
Then tweak some aspects of those profiles to have some controlled variables and multiple very similar accounts to ensure that the weighting on the algorithm is working as intended.