## Standard Security Test cases

* Try to directly access bookmarked web page without login to the system.

* Verify that system should restrict you to download the file without sign in on the system.

* Verify that previous accessed pages should not accessible after log out i.e. Sign out and then press the Back button to access the page accessed before.

* Check the valid and invalid passwords, password rules say cannot be less than 6 characters, user id and password cannot be the same etc.

* Verified that important i.e. sensitive information such as passwords, ID numbers, credit card numbers, etc should not get displayed in the input box when typing. They should be encrypted and in asterix format.

* Check Is bookmarking disabled on secure pages? Bookmarking Should be disabled on secure pages.

* Check Is Right Click, View, Source disabled? Source code should not be visible to user.

* Is there an alternative way to access secure pages for browsers under version 3.0, since SSL is not compatible with those browsers?

* Check does your server lock out an individual who has tried to access your site multiple times with invalid login/password information?

* Verify the timeout condition, after timeout user should not able to navigate through the site.

* Check Are you prevented from doing direct searches by editing content in the URL?

* Verify that relevant information should be written to the log files and that information should be traceable.

* In SSL verify that the encryption is done correctly and check the integrity of the information.

* Verify that restricted page should not be accessible by user after session time out.

* ID / password authentication, the same account on different machines cannot log on at the same time. So at a time only one user can login to the system with a user id.

* ID / password authentication methods entered the wrong password several times and check if the account gets locked.

* Add or modify important information (passwords, ID numbers, credit card number, etc.). Check if it gets reflected immediately or caching the old values.

* Verify that Error Message does not contain malicious info so that hacker will use this information to hack web site.

* Check for SQL injection attacks
* Secure pages should use HTTPS protocol
* Page crash should not reveal application or server info. Error page should be displayed for this
* Escape special characters in input
* Error messages should not reveal any sensitive information
* All credentials should be transferred over an encrypted channel
* Test password security and password policy enforcement
* Check application logout functionality
* Check for Brute Force Attacks
* Cookie information should be stored in encrypted format only
* Check session cookie duration and session termination after timeout or logout
* Session tokens should be transmitted over secured channel
* Password should not be stored in cookies
* Test for Denial of Service attacks
* Test for memory leakage
* Test unauthorized application access by manipulating variable values in browser address bar
* Test file extension handing so that exe files are not uploaded and executed on server
* Sensitive fields like passwords and credit card information should not have auto complete enabled
* File upload functionality should use file type restrictions and also anti-virus for scanning uploaded files
* Check if directory listing is prohibited
* Password and other sensitive fields should be masked while typing
* Check if forgot password functionality is secured with features like temporary password expiry after specified hours and Security question is asked before changing or requesting new password
* Verify CAPTCHA functionality
* Check if important events are logged in log files
* Check if access privileges are implemented correctly.