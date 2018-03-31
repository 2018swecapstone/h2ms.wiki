1. Use mailserver.properties.template to create mailserver.properties.template in src/main/resources folder to point to application mail service (e.g., some gmail account)
2. Modify PasswordController's getPasswordResetToken - uncomment the line "//message.setTo("my.email.address@gmail.com");" to your email address (be careful not to commit your email address - change it back after testing!).
3. Run the application (e.g., use buildrun.ps1 on win10)
4. Email user password reset token
  `curl http://localhost:8080/api/passwords/reset/admin@h2ms.org`
5. Obtain token from your email (it looks like: 085e972f-a3c0-4c55-9c61-ddbd2ee5b7e3)
6. Set new password
  `curl -H "Content-Type: application/json" -X POST -d '{"token":"085e972f-a3c0-4c55-9c61-ddbd2ee5b7e3","password":"newpassword"}' http://localhost:8080/api/passwords/reset/token`
7. Test new password by obtaining token
  `curl -X POST -d 'grant_type=password&username=admin@h2ms.org&password=newpassword' -u h2ms:secret http://localhost:8080/oauth/token`

