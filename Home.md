Welcome to the TTUYDM wiki!

Last revision: `Sun May 26 22:47:52 EEST 2024` - `0b93cf6`

# class `IUiEntry` {#classIUiEntry}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual  ~IUiEntry() = default` | 
`public int handleInput()` | 
`public void display() const` | 

## Members

### `public virtual  ~IUiEntry() = default` {#classIUiEntry_1abb9b7ef0385644577984de13ecdc7005}





### `public int handleInput()` {#classIUiEntry_1a08cb9e607db97c55ae68e00e16340340}





### `public void display() const` {#classIUiEntry_1aec40a98f5bdc7b41b9f25345942a2236}






# class `PasswordEntry` {#classPasswordEntry}

```
class PasswordEntry
  : public IUiEntry
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  PasswordEntry(WINDOW * win,int x,int y,uint16_t max_length)` | 
`public std::string & getPassword()` | 
`public virtual int handleInput()` | 
`public virtual void display() const` | 

## Members

### `public  PasswordEntry(WINDOW * win,int x,int y,uint16_t max_length)` {#classPasswordEntry_1af59d7121ea5ae010d43dd6e4ea40a790}





### `public std::string & getPassword()` {#classPasswordEntry_1a9f2fce2ac22333edde5bd76296b1c734}





### `public virtual int handleInput()` {#classPasswordEntry_1a418fdf139245719f059b4fc92e627e32}





### `public virtual void display() const` {#classPasswordEntry_1ab5e6faf86150ec6d99bcfb67c529a494}






# class `SessionEntry` {#classSessionEntry}

```
class SessionEntry
  : public IUiEntry
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  SessionEntry(WINDOW * win,uint16_t y,uint16_t x,uint16_t max_length,const std::vector< std::string > & sessions)` | 
`public std::string sessionName()` | 
`public virtual int handleInput()` | 
`public virtual void display() const` | 

## Members

### `public  SessionEntry(WINDOW * win,uint16_t y,uint16_t x,uint16_t max_length,const std::vector< std::string > & sessions)` {#classSessionEntry_1ac442b30ca30b09b917b7d2e874abd50f}





### `public std::string sessionName()` {#classSessionEntry_1a3f564cea38c55ee95b06df90b970e90f}





### `public virtual int handleInput()` {#classSessionEntry_1a4aff27d37e7119d92a42b621e666e065}





### `public virtual void display() const` {#classSessionEntry_1ac97ee97f76cc8da75a7e7af94e35a9ff}






# class `Sessions` {#classSessions}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  Sessions()` | 
`public std::vector< std::string > getAllSessionNames()` | 

## Members

### `public  Sessions()` {#classSessions_1a57ace84ad616a4a3ad87d6eab1ec344e}





### `public std::vector< std::string > getAllSessionNames()` {#classSessions_1aecef8101d87c74f66528fff24319751c}






# class `Ttuydm` {#classTtuydm}


Initialize and start the TTUYDM daemon.

To initialize and start the TTYUDM daemon, simply create an instance of this class and you're done.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  Ttuydm()` | 
`public  ~Ttuydm()` | 

## Members

### `public  Ttuydm()` {#classTtuydm_1a31dd055b8d38aed67adb3c37629b83a1}





### `public  ~Ttuydm()` {#classTtuydm_1a5bc0603c6d210dc13b150d2fd31d5f0f}






# class `UI` {#classUI}


Handle everything related to the TUI.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  UI(std::vector< std::string > * users,std::vector< std::string > * sessions)` | 
`public  ~UI()` | 
`public void initHelpStr()` | Initiate text in the this->help_str STL vector.
`public void drawHelp()` | Write all the strings from the this->help_str STL vector in the help window buffer.
`public void drawHeaderBar()` | 
`public void drawFooterBar()` | 
`public void drawWinEntryCredentials()` | 
`public void drawTime(WINDOW * win)` | 
`public void drawPasswordFailedAttempts(WINDOW * win)` | 
`public void drawPasswordAttemptsUntilCooldown(WINDOW * win)` | Draw the PAM attempts until PAM user cooldown.
`public void drawPasswordCooldown(WINDOW * win)` | Draw the PAM password cooldown time in NCurses.
`public void refreshMaxResolution()` | Refresh the maximum resolution for ncurses standard screen.
`public void wPrintWrap(WINDOW * win,const uint16_t START_Y,const uint16_t START_X,const uint16_t WIDTH,const char * STR)` | Prints a string with wrapping in a window.

## Members

### `public  UI(std::vector< std::string > * users,std::vector< std::string > * sessions)` {#classUI_1a9f5d8850ac3abf7151b59c2d7feb7878}





### `public  ~UI()` {#classUI_1a1b23d0c64c7cbb3d143d90ec532a7ccd}





### `public void initHelpStr()` {#classUI_1aa1547b28268e74f607467e71c64e0f88}

Initiate text in the this->help_str STL vector.

#### Returns
None.

### `public void drawHelp()` {#classUI_1acdbc5c271e5b35fb4d7b1ce7b9406412}

Write all the strings from the this->help_str STL vector in the help window buffer.

#### Returns
None.

### `public void drawHeaderBar()` {#classUI_1add6a3c0f674e9ddd34d05f89278f6325}





### `public void drawFooterBar()` {#classUI_1ad9f2b58fa46b10da02012405cb45fb3e}





### `public void drawWinEntryCredentials()` {#classUI_1a23a4a40345d2db9639cb0b4d9020a931}





### `public void drawTime(WINDOW * win)` {#classUI_1aa79070345223f244e007a55c679b629a}





### `public void drawPasswordFailedAttempts(WINDOW * win)` {#classUI_1a398ca570671908c50d0bc16c02509c60}





### `public void drawPasswordAttemptsUntilCooldown(WINDOW * win)` {#classUI_1a53e6d484a8d484475672240ad703ff23}

Draw the PAM attempts until PAM user cooldown.

#### Parameters
* `win` The window in which to print the Password Cooldown time





#### Returns
None.

### `public void drawPasswordCooldown(WINDOW * win)` {#classUI_1a4b0fce2292bdb8e344386ff0f7e67410}

Draw the PAM password cooldown time in NCurses.

Draw the PAM password cooldown time in NCurses in the specified WINDOW, at the center.


#### Parameters
* `win` The window in which to draw justify-center the Password Cooldown time





#### Returns
None.

### `public void refreshMaxResolution()` {#classUI_1a1bbc2fa0650596488406ec8d84c22e4b}

Refresh the maximum resolution for ncurses standard screen.

Refresh the maximum resolution for ncurses standard screen. This automatically updates UI::x_max and UI::y_max.

This method is recommended to use because you don't have to type any parameters.


#### Returns
None.

### `public void wPrintWrap(WINDOW * win,const uint16_t START_Y,const uint16_t START_X,const uint16_t WIDTH,const char * STR)` {#classUI_1a740168423ef788001b5521b52f23aeeb}

Prints a string with wrapping in a window.

This function prints the given string in the specified window, wrapping the text to fit within the specified width.

If the string contains newline characters ('\n'), they are respected as line breaks, unless the string contains only the newline character.


#### Parameters
* `win` The window to print in. 


* `START_Y` The y-coordinate of the starting position. 


* `START_X` The x-coordinate of the starting position. 


* `WIDTH` The total width, in characters, to use in the window. Text will wrap to fit within this width. 


* `STR` The string to print.





#### Returns
None.


# class `User` {#classUser}


Store, get and process POSIX user's information.

Store, get and process a POSIX user's information regarding their username, user ID, the provided password and their home path.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  User()` | 
`public void setName(const char *)` | Setter for the user's name.
`public void setUID(const uid_t)` | Setter for the user's ID.
`public void setPasswd(const std::string &)` | Setter for setting the password.
`public void setHomePath(const char *)` | Setter for the user's home path.
`public const char * getName(void) const` | Getter for user's name.
`public const uid_t getUID(void) const` | Getter for user's ID.
`public const std::string & getPasswd(void) const` | Getter for the provided password.
`public const char * getHomePath(void) const` | Getter for the user home path.
`public bool checkLogin(void)` | Check if user can authenticate with the current credentials.

## Members

### `public  User()` {#classUser_1a4a0137053e591fbb79d9057dd7d2283d}





### `public void setName(const char *)` {#classUser_1a578807b3ad668223f4f42b09476ae7db}

Setter for the user's name.



### `public void setUID(const uid_t)` {#classUser_1a3adc844dd3c91ceee875c6857f6c81de}

Setter for the user's ID.



### `public void setPasswd(const std::string &)` {#classUser_1a39d1a38a7a7140b0cc12c57e693558f4}

Setter for setting the password.



### `public void setHomePath(const char *)` {#classUser_1a03ea22f2f49dd5bad6002e918e29f78a}

Setter for the user's home path.



### `public const char * getName(void) const` {#classUser_1a9b267c2d8339c1e6361281efb9685303}

Getter for user's name.



### `public const uid_t getUID(void) const` {#classUser_1a22a352fda3cd0720da51e16c17c8e883}

Getter for user's ID.



### `public const std::string & getPasswd(void) const` {#classUser_1a19ba37182e5fb6b0c8b33915fb0ff13c}

Getter for the provided password.



### `public const char * getHomePath(void) const` {#classUser_1a189e1a743a7c3ecb7743665842cc7a98}

Getter for the user home path.



### `public bool checkLogin(void)` {#classUser_1aa0ae37d64ce609d906c8380b9641d30e}

Check if user can authenticate with the current credentials.

Check if the user can authenticate via /etc/pam.d/login with the provided credentials.


#### Returns
True if the credentials are correct, otherwise false if incorrect credentials.


# class `UserEntry` {#classUserEntry}

```
class UserEntry
  : public IUiEntry
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  UserEntry(WINDOW * win,uint16_t y,uint16_t x,uint16_t maxLength,const std::vector< std::string > & users)` | 
`public virtual int handleInput()` | 
`public virtual void display() const` | 

## Members

### `public  UserEntry(WINDOW * win,uint16_t y,uint16_t x,uint16_t maxLength,const std::vector< std::string > & users)` {#classUserEntry_1a934ad9dd87ac4e831ff9e0b0c909b02a}





### `public virtual int handleInput()` {#classUserEntry_1a8be9725418742cbcf7584236bf94939f}





### `public virtual void display() const` {#classUserEntry_1a30cabecee031e808a697012a35921999}






# class `Users` {#classUsers}


Store and process all users.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  Users(void)` | 
`public  ~Users(void)` | 
`public void addUserManuallyByName(const char)` | Setter for adding manually a user.
`public `[`User`](#classUser)` getUserByUID(const uid_t)` | Get a [User](#classUser) by passing it's ID.
`public `[`User`](#classUser)` getUserByName(const char)` | Get a [User](#classUser) by passing it's username.
`public std::vector< std::string > getAllUsernames()` | Get all usernames by a vector of type std::string.
`public void addUsersAuto(void)` | Automatically add all normal users.

## Members

### `public  Users(void)` {#classUsers_1a302c92869679934b41ae64ff9cfc17a3}





### `public  ~Users(void)` {#classUsers_1ab7fd8317f2d6af97776a654678242a44}





### `public void addUserManuallyByName(const char)` {#classUsers_1a22d42f39870c3c31c74ad8066d491f82}

Setter for adding manually a user.



### `public `[`User`](#classUser)` getUserByUID(const uid_t)` {#classUsers_1a5ba6269617ba46057c2321fa92361ca2}

Get a [User](#classUser) by passing it's ID.



### `public `[`User`](#classUser)` getUserByName(const char)` {#classUsers_1a81d52477b0c111326a0ebf3e9ca0df24}

Get a [User](#classUser) by passing it's username.



### `public std::vector< std::string > getAllUsernames()` {#classUsers_1a1416a3b0cacfc4b20366d825082be6b2}

Get all usernames by a vector of type std::string.



### `public void addUsersAuto(void)` {#classUsers_1a7a8f763ac478df72be109b0832eac6b1}

Automatically add all normal users.

Add all normal users by searching and filtering out system POSIX users.

Any users that have an UID less than 1000, are named `root` | `daemon` | `nobody` or have their shells as `/sbin/nologin` | `/bin/false` | `/sbin/halt` will be recognized as system users.


#### Returns
None.


