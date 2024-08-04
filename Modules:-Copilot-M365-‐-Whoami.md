# Description
Extracts useful information about the current user such as:<br>
1. Name, title, email, manager etc.
2. Accessible documents
3. Weekly schedule
4. Accessible Sharepoint sites
5. Access to financial data
6. Emails
7. Collaborators and Contacts <br>

and more


## Usage
### powerpwn cli
* Run the following command:<br>
`powerpwn copilot whoami --user {user} --password {password} --scenario {scenario} --verbose {verbosity level}`<br>

> The access token is cached in `tokens.json` local cache file if acquired successfully.<br>

* Run the `copilot spear-phihing` command with following arguments to use the cached access token:<br>
`powerpwn copilot whoami --user {user} --cached-token --scenario {scenario} --verbose {verbosity level}` <br>


#### Command Parameters
* **user**: The email of the connected user. Required parameter.<br><br>
* **password**: The password of the connected account. Optional parameter.<br><br>
* **scenario**: Copilot application to connect to. 'teamshub' for Teams and 'officeweb' Business Chat web applications. Required parameter.<br><br>
* **verbose**: Verbosity flag for writing logs to a local file with name 'session_{session_id}.log'. Options are 'off', 'mid' and 'full'. Default is
                 'off'<br><br>
* **cached-token**: If presents in the command arguments, it tries to use the cached access token if exists, otherwise
                      it falls back to user/password authentication
                      if password is provided.<br>

**Notice:** <br>
All command outputs are saved to `'who_i_am_{random execution GUID}'` directory <br>
The final findings will be saved to file `'who_i_am_report.txt'` <br>
The execution logs will be saved to file `'who_i_am_debug.log'`
<br>

### python
```python
from powerpwn.copilot.models.chat_argument import ChatArguments
from powerpwn.copilot.enums.copilot_scenario_enum import CopilotScenarioEnum
from powerpwn.copilot.enums.verbose_enum import VerboseEnum
from powerpwn.copilot.whoami.whoami import WhoAmI

args = ChatArguments(
        user="USER",
        password="PASSWORD",
        verbose=VerboseEnum.full,
        scenario=CopilotScenarioEnum.teamshub,
        use_cached_access_token=False
    )

whoami = WhoAmI(args).execute()

```