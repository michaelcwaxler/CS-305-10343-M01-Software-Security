# CS-305-10343-M01-Software-Security

Briefly summarize your client, Artemis Financial, and their software requirements. Who was the client? What issue did they want you to address?

The client for this project is Artemis Financial which is a financial institution looking to incorporate additional secuirty into their web applicaiton.

What did you do particularly well in identifying their software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall wellbeing?

I believe with the use of static testing, I was able to test for potential vunerabilities within the code which is something I did  well. It is crucial to utilize secure code to safeguard both your and your users' information. Loss of trade secrets and personal information can be extremely detrimental to both individuals and companies. Coding secure software contributes to information security and, ultimately, to the long-term preservation of a business's reputation. 

Which part of the vulnerability assessment was challenging or helpful to you?

I found the dependency check tool to be very helpful. The created report was a useful tool when looking for vulnerabilities and saved time over checking for each manunally. The biggest challenenge for me was suppressing vulnerabilities with the amount that were found.

How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I was able to increase layers of secuirty by using SSL cetificates, implementing the use of HTTPS, and by adding a checksum to verify secure communication. In future projects, I would look into using automation to scan for vulnnerabilities using OWASP and the dependency-check plugins. 

How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

By testing the application,  I was able to confirm that the application was functional. To check for security, I used HTTPS and a hash checksum. Before refactoring the code,  I ran a Maven depndency check which I again ran after making changes to see if any new vulnerabilities occured upon making changes.

What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

Tools such as Maven, OWASP Dependency Check, and the Spring Boot framework were key elements that I would use again in future tasks. Each tool was needed to confirm that the application was functional and that vulnerabilities were addressed and updated.

Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

If I were to use this assignmnet to show an employer in the future, it would be a good example that I have a working understanding of how to secure applications, configure and use encryption, and apply and run a report to check for vulnerabilities within an applicaiton. 
