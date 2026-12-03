# sreevathsa-cyber-NETWORKWALKS-BHAVANASI-SREEVATHSA-NW-084--094-WK4
Cybersecurity Week4 - Web Application Penetration testing

I conducted a pentest on Mediroza Hospital and the following steps were done.

Step 1. Recon Reconnaissance is the first phase of a pentest. A robots.txt file tells search engines which folders to ignore. Disallow entries reveal hidden areas of the site that the owner does not want publicly indexed. Check the robots file to find hidden folders on the target. The /patient folder is the target for this milestone. The /old folder becomes relevant in Milestone 3.

Step 2. Find the login page The robots file told us a /patient folder exists. Opening it in the browser reveals a login page, which is a common entry point to test.

Step 3. Username enumeration Username enumeration means the application reveals whether a username exists or not through its error messages. A secure login should always show the same message regardless of which field is wrong. Try a fake username with any password. username: bob password: test123

RESPONSE Username not found Now try admin. username: admin password: test123 RESPONSE Incorrect password The site gave two different messages. This confirms admin is a real account. This difference alone is a vulnerability.

Step 4. Test for SQL injection SQL injection is a vulnerability where the application places user input directly inside a database query. A single quote breaks the query syntax and causes the database to throw an error, which tells us the field is injectable. Type a single quote in the username field. username: admin' password: test123

RESPONSE Warning: mysqli_query(): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ''' at line 1 The database error confirms the login is vulnerable to SQL injection.

Step 5. Bypass the login The payload admin' -- works by breaking out of the query string with a quote, then using -- to comment out everything after it, including the password check. The database then matches admin with no password condition. username: admin' -- password: anything

RESULT Logged in. Portal page loads with 3 reports listed. Step 6. Download the 3 reports Download all 3 files from the portal. patient_report_1.pdf patient_report_2.pdf patient_report_3.pdf

Crack the Encryption Step 1. Get the hash of each PDF PDF files use password-based encryption. To crack the password we first extract a hash, which is a mathematical fingerprint of the encrypted file. The cracking tool then tries passwords from a wordlist and checks each one against the hash. Open the Networkwalks Hash Calculator and upload each PDF one by one. https://networkwalks.com/hash-calculator/ Copy the hash it gives you. It starts with 
p
d
f
.

Step 2. Crack reports 1 and 2 A wordlist is a text file containing common passwords. The cracker tries each word until one matches. The built-in list covers the most common 100 passwords in the world. Open the Networkwalks Password Cracker, paste the hash and press Start Cracking with the built-in list. https://networkwalks.com/password-cracker/

RESULTS patient_report_1.pdf → 123456 patient_report_2.pdf → password

Step 3. Crack report 3 When I tried a small wordlist fails, meaning the password is not among the most common ones. The solution then is to try a larger wordlist that covers more possibilities.
