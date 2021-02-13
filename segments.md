# Segments

## Time

Shows the current time.

![Time Segment](./images/time_segment.png)

### Options

* PL_TIME_SHOW_SECONDS=true
  * time format HH:MM:SS
* PL_TIME_SHOW_SECONDS=false
  * time format HH:MM

Add to config file with:
```
PL_SEGMENTS+=(
    'time_segment   bgcolor fgcolor'
)
PL_TIME_SHOW_SECONDS=true
```
---
## User

Show the user name with an option to show the hostname or (IP address)

![User Segment](./images/user_segment1.png)

### Options

* PL_USER_SHOW_HOST=true
  * 'username' or 'username@hostname'
* PL_USER_USE_IP=false
  * 'username@127.0.0.1'

Add to your config file:
```
PL_SEGMENTS+=(
    'user_segment   bgcolor fgcolor'
)
PL_USER_SHOW_HOST=true
PL_USER_SHOW_IP=true
```
---
## Path

Show the current directory.

![Path Segment](./images/path_segment.png)

### Options

* PL_PATH_TRIM=0
  * Full path
* PL_PATH_TRIM=1
  * Current,path
* PL_PATH_TRIM=n
  * Trim the path, 'n' being the number of trailing directories to retain 

Add to the config file:
```
PL_SEGMENTS+=(
    'path_segment    bgcolor fgcolor'
)
PL_PATH_TRIM=3
```
---
## Background Jobs

Shows the number of running background jobs.

![Background Jobs Segment](./images/background_jobs_segment.png)

Add to the config file:
```
PL_SEGMENTS+=(
    background_jobs bgcolor fgcolor'
)
```
---
## Read-only

Indicates a read only directory

![Read Only Segment](./images/read_only_segment.png)

Add to the config file:
```
PL_SEGMENTS+=(
    read_only_segment   bgcolor fgcolor'
)
```
---
## Return Code

Shows the return code when the last command fails.

![Return Code Segment](./images/return_code_segment.png)

Add to the config file:
```
PL_SEGMENTS+=(
    'return_code_segment bgcolor fgcolor'
)
```
---
## Newline

Line break to split the prompt over multiple lines.

![Newline Segment](./images/newline_segment.png)

Add to the config file:
```
PL_SEGMENTS+=(
    'newline_segment'
)
```
---
## Prompt

A simple prompt which indicates a normal or root user.

![Prompt Segment](./images/prompt_segment.png)

### Options

* PL_PROMPT_ROOT_FG=White
  * Color when user is root
* PL_PROMPT_ROOT_BG=Red
  * Background color when user is root

Add to the config file:
```
PL_SEGMENTS+=(
    'prompt_segment'
)
PL_PROMPT_ROOT_FG=White
PL_PROMPT_ROOT_BG=Red
```
---
## Battery

A battery power indicator.

![Battery Segment](./images/battery_segment.png)

Add to the config file.
```
PL_SEGMENTS+=(
    'battery_segment'
)
```
---
## Duration

Shows the time taken by the last command.

![Duration Segment](./images/duration_segment.png)

Add to the config file:
```
PL_SEGMENTS+=(
    'battery_segment'
)
```

---
## Git

Indicates a git repository and its status.

### Options

* PL_GIT_DIRTY_FG=fgcolor
  * Foreground color when repository is modified
* PL_GIT_DIRTY_BG=bgcolor
  * Background color when repository is modified
* PL_GIT_AHEAD=true
  * Optional segment to show when the repository is ahead or behind
* PL_GIT_MODIFIED=true
  * Optional segment to Show number of modified files
* PL_GIT_STAGED=true
  * Optional segment to show number of staged files
* PL_GIT_CONFLICTS=true
  * Optional segment to show number of conflicts
* PL_GIT_UNTRACKED=true
  * Optional segment to show number of untracked files
* PL_GIT_STASH=true
  * Optional segment to show number of stashed changes

Add to the config file:
```
PL_SEGMENTS+=(
    'battery_segment'
)
```

---
## Screen Session
---
## SSH
---
## Virtual Env
---
## Conda Env
---
## Kubernetes
---
## AWS Profile