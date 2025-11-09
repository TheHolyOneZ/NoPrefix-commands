# NoPrefix-commands
This extension allows certain users to use bot commands without typing the prefix. Instead of typing `!help`, authorized users can just type `help` and the command will work normally.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# No Prefix Commands System Documentation

## What is this extension?

This extension allows certain users to use bot commands without typing the prefix. Instead of typing `!help`, authorized users can just type `help` and the command will work normally.

## Main Features

### Easy Command Access
- Type commands without the bot prefix
- Works with any bot command that exists
- Saves time for frequent command users

### Role-Based Control
- Only users with specific roles can use no-prefix commands
- Server administrators control who gets access
- Can be enabled for everyone or just certain roles

### Safety Features
- All original command permissions still work
- Dangerous commands are blocked by default
- Admin commands still require admin permissions
- No security bypassing - just convenience

### Management Panel
- Interactive buttons to control settings
- Easy role management through Discord interface
- Real-time testing to check if setup works
- Clear status display showing current configuration

## Available Commands

### Main Command
- `!noprefix` - Opens the control panel with buttons and current settings

### Setup Commands
- `!noprefix toggle` - Turn the system on or off
- `!noprefix global` - Let everyone use no-prefix, or just specific roles
- `!noprefix addrole @RoleName` - Give a role permission to use no-prefix commands
- `!noprefix removerole @RoleName` - Remove a role's permission

### Safety Commands  
- `!noprefix blacklist commandname` - Block a command from being used without prefix
- `!noprefix whitelist commandname` - Allow a previously blocked command
- `!noprefix test` - Check if the system is working properly

## How to Set Up

1. **Enable the system**: Use `!noprefix toggle` to turn it on
2. **Choose access level**: 
   - Use `!noprefix global` to let everyone use it
   - Or use `!noprefix addrole @RoleName` to limit it to specific roles
3. **Test it**: Use `!noprefix test` to make sure everything works

## Control Panel Buttons

When you use `!noprefix`, you get an interactive panel with these buttons:

- **Toggle System** - Turn the whole system on/off
- **Global Toggle** - Switch between everyone or role-only access
- **Manage Roles** - Add/remove roles that can use no-prefix
- **Command Settings** - Block or allow specific commands
- **System Info** - Learn how the system works and security details
- **Refresh Status** - Update the display with current settings

## Security Information

### What this system CANNOT do:
- Give users extra permissions they don't have
- Let non-admins use admin commands
- Bypass any security checks
- Override role restrictions
- Access owner-only commands

### What this system DOES:
- Remove the need to type prefixes for convenience
- Keep all original security intact
- Use the real user's permissions for everything
- Provide easy access for authorized users

### Example:
If a regular user tries to use `globalban webhook` (an admin command):
- System converts it to `!globalban webhook`
- Bot checks if user has admin permissions
- User gets "Access Denied" because they're not admin
- Same result as if they typed `!globalban webhook` manually

## Who Should Use This

- **Server Staff**: Moderators and admins who use commands frequently
- **Bot Managers**: People who configure and manage the bot regularly  
- **Power Users**: Trusted members who help with server management
- **Anyone**: If server owner enables global access

## Safety Notes

- The system blocks dangerous commands like `eval` and `exec` by default
- All command permissions work exactly the same as before
- Only administrators can change the no-prefix settings
- You can always turn it off if there are any issues

## Common Questions

**Q: Will this let people use admin commands without being admin?**
A: No! All permission checks still work normally. Non-admins still can't use admin commands.

**Q: What if someone abuses this feature?**
A: Remove their role from the authorized list, or turn off global access.

**Q: Does this work with all commands?**
A: Yes, except for commands that are specifically blacklisted for safety.

**Q: Can I limit it to only certain commands?**
A: Yes, you can set up a whitelist of allowed commands only.

This system is designed to make using the bot more convenient while keeping it completely secure.
