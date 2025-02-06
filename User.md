# User
> *represents a User returned from the Roblox API*

| Property | Type | Description |
|-|-|-|
| name | string | The username of the user. |
| displayName | string | The display name of the user. |
| id | number | The ID of the user. |
| description | string | The description of the user. |
| avatar | string | The user's profile picture URL. |
| verified | boolean | Whether or not the user has the verified checkmark. |
| banned | boolean | Whether or not the user's account is banned/terminated. |
| created | number | The unix epoch representing the date the user was created. |
| profile | string | The URL to the user's profile. |
| hyperlink | string | The URL to the user's profile hyperlinked to their username with markdown. |

A User object is returned upon a request to fetch a user via **`ropi`**.
*Example:*
```lua
{
	name = "ExampleRobloxUser123",
	displayName = "Example",
	id = 123456789,
	description = "Hi! I made this account as an example for ropi.",
	avatar = "https://t0.robloxcdn.com/Tg3OD132OTg0N4zg5MzQ16MjQz346MjM0OQ.png",
	verified = false,
	banned = false,
	created = 1738859729,
	profile = "https://roblox.com/users/123456789/profile",
	hyperlink = "[ExampleRobloxUser123](https://roblox.com/users/123456789/profile)"
}
```