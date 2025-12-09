
# TODO

> Please use the below questions as guidelines to help you think and plan your Learning Reflection Report

## 1. How was your experience testing the given Webapp?

Testing the GitLab web application was an insightful and practical experience. I found GitLab's user interface to be well-designed and easy to follow, which made it convenient to navigate through different test scenarios. The experience helped me understand the process of testing and real-world testing challenges, especially when dealing with CRUD operations and verifying different user workflows. Testing the registration, project creation, and issue management features provided valuable hands-on experience in identifying both positive and negative test scenarios. This experience taught me to be methodical in testing an application. While my interest lies in software development, it is valuable to have understanding of its testing as well.

## 2. How did you write or manage your test case? Describe the process.

I followed a structured approach to write and manage test cases. Firstly, I analyzed the application functionality by exploring each page and understanding the user workflows. For example, for the sign up page, I was first experimenting with wrong emails, no passwords and getting familiar with its error handling before continuing to build the test case (postive or negative ones). By gaining experience and visually seeing the initial random test outputs, it gave me insight in how I should structure the test cases. Also, I watched first the project overview video which helped further internalize in what I need to be doing. Therefore, orientation was critical before building the test cases. I found the structure of writing the settings, variables and test cases to be clear and methodical. After writing the settings and variables through the insight gathered in reading the instructions, watching the project overview video; I categorized test cases into Positive Tests (happy path scenarios) and Negative Tests (error handling scenarios). For each test case, I defined clear pre- and post-conditions, variables, test steps, test data, and output. I used variables to store test data for easy maintenance and reusability. I followed the template provided which had clear instructions to follow. I ensured test cases covered different aspects like validation messages, error handling, and successful operations. Each test case was written to be independent with the steps detailed to execute it.

## 3. Do you recommend any other tools or styles for Test case management. 

I do not have much experience in software testing so it is hard to tell definitely. However, the following come to mind: 

1. KanBan board which shows what are tested and still remain to be tested. It would provide a clear overview of the testing process as a whole.  

2. Spreadsheets and PowerBI: For testing, using something like Excel or Google Sheets providing templates could be useful in building the categories. I do not know but maybe if that could be integrated with PowerBI to deliver visual reports of test cases, that would be beneficial as well.  

3. Obsidian is also a great note-taking and knowledge management application for keeping track of testing processes at a larger scale. Obsidian has a graph view feature, which is like a network or “brain map” of your notes, showing how they’re connected. It’s great for visual thinkers because you can see relationships between ideas at a glance. This would help to organize the test cases, see the links and have a bird view and detailed descriptions of testing processes.  


## 4. Which IDE (Visual Code or Atom or else) have you used to edit files?

I used Visual Studio Code (VS Code) as my main IDE for this assignment. VS Code is excellent for this type of work because of its built-in Git integration for version control, integrated terminal for running Git commands, previewing markdown preview feature which helped with visualization of the formatted document (md file), easy-to-use multi-file editing and search across. These functions or features together helped completing this assignment more efficiently.  
     
## 5. Did you find any trouble? how did you solve the trouble?

Some sections of the testing process were unclear to me, for example, if I should make the credentials visible or not, or how should I correctly write the bug report on whom to assign to with what tags etc. The project overview video was helpful in answering them, for example, in the timestamp 45:20, I learnt from the teacher that making the credentials visible was not important. Therefore, I was able to proceed forward and do the testing where the focus was. Overall, in my view, this assignment was well organized and was clear to complete which I appreciated.  

## 6. Did you find any trouble using Github? have you used Github before? where?

There was no trouble in using GitHub. Multiple labworks or hands on assignments completed in other study units of Laurea UAS have made me well versed with using GitHub. I even remember the commands by heart. I have also used GitHub in some personal projects, so the basic operations were familiar. 

Previously I have used GitHub for academic programming assignments, personal coding projects and some collaborative group projects. In this assignment, I had to be careful in removing sensitive credentials before committing, so one of the key learning points regarding GitHub was to always review files before committing to ensure no personal credentials (usernames, passwords) are accidentally pushed to the public repository. Fortunately, I had some practice on such sensitivity cases where I had to make sure not push API keys etc.  

## 7. If in the future if you need to automate these test cases, which framework or language will you use? and describe why (Robot Framework, Cypress, Selenium, or any other )

I would go with JavaScript as the go-to programming language because I am more familiar with it than others. In addition, I would choose the framework Cypress for many reasons. Firstly, Cypress is an open-source testing tool built on JavaScript, which I’m most familiar with. It makes testing web apps fast and easy by running right in the browser and giving real-time feedback. Cypress is described to be simple to set up, and functions well with modern JavaScript frameworks. Moreover, it has helpful features like automatic waiting, time travel for debugging, and even screenshots and videos of tests. In addition, it is open source which means there’s a big community and plenty of resources to learn from (Lambdatest 2025; Cypress.io, Testing is the Key to Continuous Innovation.)

References

Lambdatest. 2025. Cypress JavaScript Tutorial: A Step-by-Step Handbook. Accessed 8 December 2025. https://www.lambdatest.com/learning-hub/cypress-javascript

Cypress.io. Testing is the Key to Continuous Innovation. The Story of Cypress.io. Accessed 8 December 2025. https://www.cypress.io/about-us/our-story

## 8. Kindly search the term `Tester` `Automation Tester` glassdoor and LinkedIn or any other job search website. Currently, list the skills and competencies that are most in-demand in software testing

Based on current job market analysis, the most in-demand skills and competencies for software testing roles include:

- Hands-on experience with automation testing tools and frameworks such as Robot Framework, Selenium, Appium, or similar.
- Strong programming/scripting skills in JavaScript and/or Python
- Experience working with CI/CD tools and pipelines
- Solid understanding of software QA methodologies, tools, and processes
- Excellent problem-solving and analytical skills
- Strong communication skills and ability to work collaboratively in a hybrid team environment

## 9. **Let's assume** that if you are going to continue with the career in Software Testing, which technical and soft skills do you need to fill up the blank in your resume?

I have worked for over 10 years in the field of social services, so working in teams and having the soft skills needed to interact with people of all backgrounds is my strength. In my view, I need to build more technical skills, such as how to apply automated testing using different tools and frameworks like Cypress or Robot Framework, improve my programming skills, and become more efficient with the theoretical knowledge in software testing overall. I have taken several programming courses where I developed websites or mobile applications, but this is the first and only course I have taken on software testing, so expanding my technical knowledge and skills here is the gap I need to fill in my resume.

## 10. Write short Learning Reflection and  Free words Do you think that project helped in putting theoretical knowledge into practice? Describe? (is there anything else that you would like to share with us concerning the current study module). e.g. regarding the quality of content and your learning (or) improvement ideas? 

This assignment was extremely useful in combining theoretical knowledge with hands-on practice. Writing actual test cases for a real application (GitLab) was far more enlightening than just reading about test case design. I had to think critically when performing the tests to understand how users might interact with the system. This assignment provided the hands-on experience needed to truly understand how testing works in real-world scenarios. The project helped me realize the importance of both positive and negative testing. It's not enough to test that things work correctly; you must also verify that proper error handling exists. Creating the bug report taught me how to communicate issues clearly and professionally. This is a crucial skill that theoretical lessons alone cannot fully develop. Also, it came as a surprise when I first learnt that even a typo can be considered a bug. 

According to my own learning experiences, I internalize theoretical knowledge better when I have practical assignments that go with it. By essense, I am a person who learns by doing and through materials that are visual. This hands-on assignment helped me to build a better understanding of software testing. 

This study unit was well organized and met the standards of a 5 credits study unit. This hands-on assignment was excellent ending to the study unit. The project overview video was very useful as well. Overall, the study unit was balanced, unlike some other study units experienced in Laurea UAS. 
