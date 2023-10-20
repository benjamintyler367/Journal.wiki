1) What is bash, how is it used
Bash is a scripting software used to automate things such as coding and software testing, it does tasks that can be automated for you so you can do less work on the repetitive parts of your job. If you have a task such as setting up computers with administrator settings you can run a bash script that you made to get that task done for you. bash was realsed on June 8th 1989 and runs in operting systems such as unix like 

2) What is curl, how is it used
Curl is a command line tool that is used for transferring data over ULSs. Curl is also written as cURL which stands for client for URLs, cURL supports a number of protocols such as HTTP, HTTPS, FTP, FTPS, SCP, SFTP, LDAP, and many others. Curl can be used for fetching data using `curl https://www.example.com`, it can be used for sending data using `curl -X POST -d "key1=value1&key2=value2" https://api.example.com/endpoint`, it can be used for uploading files using `curl -T localfile.txt ftp://ftp.example.com/upload/`, it can also be used for authentication `using curl -u username:password https://api.example.com`, in the lab we used one of its uses which is headers using a command like this `curl -H "Content-Type: application/json" https://api.example.com`, it can autoamticlly follw HTTP redirects using a command like this `curl -L https://example.com` and finally Curl allows you to control the output format and save the response to a file using a command like this `curl -o output.html https://www.example.com`. Curl also has more advanced features such as being able to set proxy servers, limit upload/download speeds and more.  

3) Where is apache2 logs and what do they record


4) How can scripting (bash scripts) help analyze apache2 logs


5) What are some of the open source apache log analysis tools, introduce a few and discuss their features. 

