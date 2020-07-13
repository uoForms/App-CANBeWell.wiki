General deployment/release Process:

1. Change Request from Client:
   
   CONTENT CHANGE Request:
   Once changes are given by Client- 
   * Excel sheets are updated with relevant information
   * Excel sheets are cleaned if necessary
   * Excel sheets are converted to JSON files and both files are updated in a new folder on Google Drive - 
     https://drive.google.com/drive/u/1/folders/1LIsTj8L2F9uVbIIySDUbWf3bAxNucP6K
   
   FEATURE CHANGE Request:
   Changes are made directly on code by the development team

2. Development team updates the new changes on the test website 
  
3. Test/Development coordinator will release a message for the team with details for test and a message to begin testing on TEST WEBSITE 

4. Test process:
   * Testing takes place and test results are updated in the relevant folder 
     (https://drive.google.com/drive/u/1/folders/1g7FDKSlUB0Ai1RqIiRCeBaKYIRl5mvP0)
   * Test coordinator verifies the results, checks if the issue/defect is valid and asks respective tester to raise the issue on Github, if 
     valid.
   * The tester raises the issue/defect on Github and mentions the Github number in the test result to maintain traceability.
   * Row number/Column number of the issue is mentioned in the test results to better identify the issue.

5. The issues/defects are communicated to the development team by the test coordinator

6. Necessary fixes are made by the development team and modified code is deployed to production

7. Once the deployment is made, Test/Development coordinator will release a message for the test team to begin testing on PRODUCTION WEBSITE 
   (NO TESTING will happen on production until this communication is made, as it has the potential to cause an error in the analytics)

8. For testing on the production website - priority is given to Github issues raised while testing on the test website, followed by other 
   tests (communicated by Test coordinator earlier)

9. Same as Step 4

10. Optimum testing is to have ZERO defects during production ie. No Defect leaks from TEST Website testing to PRODUCTION website testing.
    Testers MUST focus on Optimum testing.
 
