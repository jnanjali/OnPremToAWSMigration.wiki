- Jenkins was shutdown to save cost
- Restarted jenkins and started seeing crumb error
- Crumb error details

![ScreenShot](https://github.com/jnanjali/OnPremToAWSMigration/blob/master/screenshots/jenkins-crumb-error.png)

- Jenkins Logs for the crumb error

![ScreenShot](https://github.com/jnanjali/OnPremToAWSMigration/blob/master/screenshots/jenkins-log.png)

- Manage Jenkins---> Security --->Configure Global Security

![ScreenShot](https://github.com/jnanjali/OnPremToAWSMigration/blob/master/screenshots/jenkins-configure-global-security.png)

- Enable Proxy compatibility in CSRF protection

![ScreenShot](https://github.com/jnanjali/OnPremToAWSMigration/blob/master/screenshots/jenkins-csrf-protection.png)