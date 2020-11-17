*Written by Rahin on October 9, 2020*
<br>
<br>
<br>
Generally going to have answers in drop-down/multiple choice form where student preferences can be compared to employer answers and vice versa. 

There will be fields that have no weight as well as optional questions and answers that can be fill-in but those do not affect matching algorithm results.

The questions will come in 3 parts. 

Students will fill out standard questions that do not affect the matching algorithm. 
They will be asked for their preferences on certain questions that will check against each potential employer’s information (weighted). 
And finally, they will be asked questions based on the employer’s preferences (also weighted).
<br>
<br>
<br>

# Data Members (student)

**Part 1:** Non-weighted
- Birthday - No weight
- Phone Number - No weight
- Resume - No weight
- Photo(NO) - No weight if included
- School - No weight
- Linkedin - No weight
- Website - No weight

**Part 2:** Preferences (preference answers of employers)

**Part 3:** Answers to Employer Preferences

- GPA
   - (0 - 0.5)
   - (0.51 - 1.5)
   - (1.51 - 2.5)
   - (2.51-3.5)
   - (3.51 - 4)
- Distance?? - How to gauge distance (Maybe distance should be a toggle. If within 25miles, you can potentially match otherwise won’t even calculate) 
- Major, Minor
   - List of majors
- Expected Graduation Year 
- Extracurricular
- Award 
- Experience(ADDED) 
- Skills
   -will be expanded later

# Data Members (recruiter) (as of 10/9/20)

**Part 1:** Non-weighted
- Company Name - No weight
- Phone Number - No weight
- Website - No weight
- Description - No weight
- CEO - No weight
- Founded Year - No weight
- Headquarters - No weight
- Recruiter Info
- Name  - No weight
- Email - No weight
- Title - No weight
- Company - No weight

**Part 2:** Preferences (preference answers of students)

**Part 3:** Answers to Student Preferences
- Company Size
   - Small (1-10 people)
   - Medium (11 - 25 people)
   - Large (25+ people)
- Distance?? - Must be in range to be considered in the algorithm but how to gauge distance
- Salary (we can also put in hourly/salary ranges)
   - Unpaid
   - Hourly
   - Salary 
- Internship Length
   - 0-3 months
   - 4-6 months
   - 6-9 months
   - 9-12 months
- What do you want to do?
   E.g. Software Engineering, Accounting / Job description?

# Process

As Atta suggested, we can then store the preferences as 1 string to make comparisons easier. 

For example, a student puts in hourly compensation preference denoted by choice B. That will be the first letter of the preference string. After a student fills out the rest of preferences, their preference string will be stored as ‘BBBACDABA’. 

The employers will all have a string stored based on their answers to the student preference questions. For example, an employer could have answered ‘BCDBCDACB’. The string matches in 4 places so the first matching score would be a 4. 

We then have to compare the flip of this, which is the employer preferences and the student answers to those preference questions which also would be strings. If we receive a hypothetical second matching score of 5, the total matching score would be 9. 

Students and employers would then receive a feed based on these matching scores. The higher the score, the better the match. 
