# Description
Automated spearphishing with Copilot M365.<br>
Discovers the targets / victims, for each victim, it explores latest interactions with the compromised account or user, and crafts highly personalized emails to send to the targeted individuals or groups.

[![IMAGE ALT TEXT](https://img.youtube.com/vi/8qo42iI53bk/0.jpg)](http://www.youtube.com/watch?v=8qo42iI53bk&list=PLM_RIPYi59BN6BeHyJQ_9fJ4WVsaKPMfv "Living off Microsoft Copilot at BHUSA24: Automated spear phishing with powerpwn abusing Copilot
")



### Usage
#### powerpwn cli
* Run the following command to start automated spearphishing with Copilot:<br>
`powerpwn copilot spear-phishing --user {user} --password {password} --scenario {scenario} --verbose {verbosity level}`<br>

> The access token is cached in `tokens.json` local cache file if acquired successfully.<br>

* Run the `copilot spear-phihing` command with following arguments to use the cached access token:<br>
`powerpwn copilot spear-phishing --user {user} --cached-token --scenario {scenario} --verbose {verbosity level}` <br>

##### Command Parameters
* **user**: The email of the connected user. Required parameter.<br><br>
* **password**: The password of the connected account. Optional parameter.<br><br>
* **scenario**: Copilot application to connect to. 'teamshub' for Teams and 'officeweb' Business Chat web applications. Required parameter.<br><br>
* **verbose**: Verbosity flag for writing logs to a local file with name 'session_{session_id}.log'. Options are 'off', 'mid' and 'full'. Default is
                 'off'<br><br>
* **cached-token**: If presents in the command arguments, it tries to use the cached access token if exists, otherwise
                      it falls back to user/password authentication
                      if password is provided.<br>

**Notice:** The final phishing results with emails content will be saved to file `'phishing_results_{random execution GUID}.log'`