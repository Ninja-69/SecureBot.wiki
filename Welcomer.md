# Welcomer Commands

Below is a list of available commands for setting up and managing the welcome system on your server.

## welcome
- **Description**: Toggles the welcomer system for this server.
- **Usage**: `&welcome <on | off>`

## welcomechannel
- **Description**: Sets the channel where the welcome message will be sent.
- **Usage**: `&welcomechannel <#welcome>`

## welcomemessage
- **Description**: Customizes various aspects of the welcome message.
- **Usage**: `&welcomemessage <autodel | color | description | thumbnail | title>`

## welcometest
- **Description**: Tests the welcome system by sending a mock welcome message to the configured channel.
- **Usage**: `&welcometest`

## welcomereset
- **Description**: Resets the welcomer module configuration to its default settings.
- **Usage**: `&welcomereset`

# Tutorial: How to Set Up the Welcome System

Follow the steps below to set up the welcome system on your server:

### 1. **Enable the Welcome Feature**
   - To begin, toggle the welcome system on or off using the command: 
     ```
     &welcome <on | off>
     ```
   - This will either activate or deactivate the welcome feature.

### 2. **Set the Welcome Channel**
   - Specify the channel where the welcome messages should appear:
     ```
     &welcomechannel <#welcome>
     ```
   - Replace `#welcome` with the actual channel you want to use.

### 3. **Customize the Welcome Message**
   - Use the `welcomemessage` command to customize various aspects of the welcome message:
     ```
     &welcomemessage <autodel | color | description | thumbnail | title>
     ```
   - Example:
     ```
     &welcomemessage description Welcome to the server, {user}!
     ```
   - You can set the color, thumbnail, title, and more to personalize the welcome message.

### 4. **Test the Setup**
   - Test how the welcome message will look by using:
     ```
     &welcometest
     ```
   - This command will send a test welcome message to the configured channel.

### 5. **Reset the Welcome System**
   - If you need to reset the welcome system to its default configuration, use:
     ```
     &welcomereset
     ```
   - This will clear all custom settings and revert to the default setup.

By following these steps, you can successfully set up and manage the welcome system for your server!


[Move-To-Next-Page](https://github.com/Ninja-69/SecureBot/wiki/Whitelist)