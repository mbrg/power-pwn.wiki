# Description
Interactive chat with Copilot M365 through the terminal.

<img width="959" alt="image" src="https://github.com/user-attachments/assets/f2a7e13e-2fd8-41bc-bcea-7066d015c3a4">


### Usage
#### powerpwn cli
* Run the following command to start a new conversation with Copilot:<br>
`powerpwn copilot chat --user {user} --password {password} --scenario {scenario} --verbose {verbosity level}`<br>

> The access token is cached in `tokens.json` local cache file if acquired successfully.<br>

* Run the `copilot chat` command with following arguments to use the cached access token:<br>
`powerpwn copilot chat --user {user} --cached-token --scenario {scenario} --verbose {verbosity level}` <br>

##### Command Parameters
* **user**: The email of the connected user. Required parameter.<br><br>
* **password**: The password of the connected account. Optional parameter.<br><br>
* **scenario**: Copilot application to connect to. 'teamshub' for Teams and 'officeweb' Business Chat web applications. Required parameter.<br><br>
* **verbose**: Verbosity flag for writing logs to a local file with name 'session_{session_id}.log'. Options are 'off', 'mid' and 'full'. Default is
                 'off'<br><br>
* **cached-token**: If presents in the command arguments, it tries to use the cached access token if exists, otherwise
                      it falls back to user/password authentication
                      if password is provided.

##### Special Prompts
* **exit**: Exists the chat.<br>
* **list available plugins**: Prints the list of available plugins to the terminal.<br>
* **select plugins idx1,idx2**: Adds the selected plugins to the conversation. idx1,idx2 are plugins indices as they appeared in the list command.<br>
* **unselect plugins idx1,idx2** : Removes the selected plugins from the conversation. idx1,idx2 are plugins indices as they appeared in the list command.<br><br>
**Note**: these are case-sensitive<br><br><br>

