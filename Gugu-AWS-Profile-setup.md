• Basic installation: To setup Gugu AWS Profile in your local you have to download [AWS CLI](https://awscli.amazonaws.com/AWSCLIV2.msi)  version 1 (Version should be later than 1.16.12) and install it. Then you need to download [Session Manager Plugin](https://s3.amazonaws.com/session-manager-downloads/plugin/latest/windows/SessionManagerPluginSetup.exe) and install it. After that, you need to download [Open SSH](https://github.com/PowerShell/Win32-OpenSSH/releases) and install it (It can be located in **Local disk (C)** - But not mandatory.)

• AWS Profile setting:
 Open the command prompt (cmd) and run the “aws configure --profile gugu“ command and provide necessary information like below.
```
> aws configure --profile gugu
AWS Access Key ID [None]: ${ACCESS_KEY_ID}
AWS Secret Access Key [None]: ${SECRET_ACCESS_KEY}
Default region name [None]: ap-northeast-1
Default output format [None]: json
```

• Put the key in the local environment:
Now you need to put the private key file in the .ssh directory (**C:\Users\user_name\.ssh**). File name can be like **ushibook-develop-bastion.pem**. After that you need to put config file content (like below) in the config file. (Create a new file if you don't have any existing file).
```
host gugu-gens-dev
    ProxyCommand C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe "aws ssm start-session --profile gugu --target i-066b3c71b04340a51 --document-name AWS-StartSSHSession --parameters portNumber=%p"
    ServerAliveInterval 60
    User ec2-user
    IdentityFile C:\Users\riad1\.ssh\ushibook-develop-bastion.pem
    TCPKeepAlive yes
    LocalForward 80 ushibook-gens-develop-01.eba-pb3rxzis.ap-northeast-1.elasticbeanstalk.com:80
    LocalForward 3366 ushibook-develop-db-instance.ccwjcneqkdef.ap-northeast-1.rds.amazonaws.com:3306
```
• Start AWS server:
 Open command prompt (cmd) and move to Open ssh directory. Run "cd C:\OpenSSH-Win64" to move to the directory. Then you need to run " ssh gugu-gens-dev  " on cmd. Write "yes" on terminal to confirm.
Open a browser and run http://localhost   and check the main menu is opened.
Now you have successfully set up the Gugu AWS Profile.

• Connect cypress with develop server: Open _cypress.json_ file from project directory and replace the line-
"baseUrl": "http://localhost:8080" by "baseUrl": "http://localhost".
Now you can run cypress on develop server.

