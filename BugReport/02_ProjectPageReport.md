
## Summary (Summarize the bug encountered concisely)

There is a typo in GitLab's project creation button text. Instead of the text being "Create blank project," it is "Create black project." Therefore, the word "blank" is misspelled as "black" on the project creation page. This typo can cause confusion for users when creating a new empty project.  

## Steps to reproduce     

Step 1: Navigate to GitLab sign-in page at https://gitlab.com/users/sign_in  
Step 2: Log in with valid credentials  
Step 3: Navigate to the project creation page at https://gitlab.com/projects/new#  
Step 4: Observe the button text on the project creation tab. Notice it says "Create black project" than "Create blank project". The word "black" should be "blank".    

## What is the current bug behavior?

The button/tab displays the text "Create black project" instead of the correct text "Create blank project". This typo appears on the project creation interface where users select the type of project they want to create. 

## What is the expected correct behavior?

The button/tab should display "Create blank project" instead. This would more accurately describe the action of creating an empty or blank project. The word "blank" correctly indicates an empty starting point. 
  
## Relevant logs and/or screenshots

The figure below shows the bug reported where project creation button text is incorrectly written as "black" than "blank":

![Bug report: Fix typo "black"](/Image/Bug_Screenshot_create_black.png)     

## Possible fixes

To fix the bug, the figures below provide example outputs of the corrected button text to "blank": 

**Example 1:**
![Bug_Project_create_blank](/Image/Bug_Project_create_blank.png)

**Example 2:**
![Bug_fixed_blank](/Image/Bug_fixed.png)

The fix requires updating the UI text or label in the project creation page component. Changing this text from "black" to "blank" should be a simple string replacement in the frontend source code. The following steps are recommended:  

Step 1: Locate the project creation page template file.  
Step 2: Find the text string "Create black project".  
Step 3: Replace it with "Create blank project".  
Step 4: Verify the change across all supported languages if internationalization is applied to the GitLab page.  

## Whom do you report/ Assign To/ Tags

/label ~bug, ~typo ~UI-investigation-required ~fix_text ~GitLab_bug  
/cc @project-manager, @product-owner, @product-manager, @GitLab-team  
/assign @quality-assurance-tester, @frontend-developer, @developer  

## Priority

Priority level = **Minor**

**Description**

This is a minor bug because it does not crash the page or affect the functionality of creating a new project. While the feature works correctly, the typo may just cause momentary confusion for users. Despite the issue being minor, it should be fixed in the next regular maintenance cycle because correcting it would make the user interface appear more professional and of higher quality.

