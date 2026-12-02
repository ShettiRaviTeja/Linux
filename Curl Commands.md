# curl Commands
- curl stands for Client URL.
- It is a command-line tool used to transfer data between your machine and another server using protocols such as HTTP, HTTPS, FTP, SFTP.
- For example, imagine you have two servers:
  - Server A: Your Linux Machine.
  - Server B: An application server hosting an API.
- You want to communicate with Server B from Server A.

## Important curl commands
1. curl https://example.com : Displays the response body.
2. curl -I https://example.com : Headers
3. curl -i https://example.com : Headers and body
4. curl -IL https://example.com : Follows the redirects
5. curl -v https://example.com : Displays detailed info about how it communicates with the server.
6. curl -O https://example.com/robots.txt : Download the file with the original filename into the directory.
7. curl -o myfile.txt https://example.com/robots.txt : Custom filename.
8. curl -s -o /dev/null -w "%{http_code}\n" https://example.com : Display only the HTTP response code.
9. curl -H "Accept: application/json" https://httpbin.org/anything : Sending custom HTTP headers.
10. curl -X POST -H "Content-Type: application/json" -d '{"name":"Ravi","age":23}'
https://httpbin.org/anything : Sending the json request data to the server.

- Important point: When you use -d with curl, it automatically uses POST unless you explicitly specify another method.

11. -o : Stands for output and it saves the server's response into a file instead of displaying the response directly in the terminal.
12. curl -u username:password https://httpbin.org/basic-auth/username/password : Authentication to access the API.
13. curl -k https://example.com : Insecure, means curl won't check the certificate and skip the certificate validation.
- Important: This can expose you to man-in-the-middle attacks. Use it only for controlled testing, not normal production communication.
