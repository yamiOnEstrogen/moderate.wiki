# MembersFile Explanation

The `--file` option in this script allows users to import a file named `members.txt` for processing. The `members.txt` file is expected to follow a specific format defined by the [MembersFile](https://github.com/0xYami/moderate/wiki/MembersFile) specification documented in the project's GitHub Wiki.

### MembersFile Format

The `members.txt` file should consist of lines where each line represents a user to be processed. Each line should contain two parts enclosed in parentheses:
1. **Username:** The first part is the username, which is the display name of the user on the platform.
2. **URL:** The second part is the user's URL, providing the link to their profile.

Example:
```txt
JohnDoe (https://www.example.com/profile/johndoe)
AliceSmith (https://www.example.com/profile/alicesmith)
```

### How It Works

When the script is executed with the `--file` option, it reads the `members.txt` file and iteratively processes each line. For each user specified in the file, it opens a new web browser window using Selenium, navigates to the provided user URL, and scrapes information about the user.

The information collected includes:
- User's Name
- Display Name
- Various counts related to the user's profile (e.g., followers, following, etc.)
- Avatar Image (downloaded and saved as avatar.jpg)

Additionally, if the `--icapture` option is specified, the script captures the 3D avatar on the user's profile and saves it as a GIF (`3d_avatar_capture.gif`). If the `--capture-page` option is specified, a screenshot of the full user profile is taken and saved as `user_profile.png`.

### Usage Example

```bash
python user.py --file members.txt
```
