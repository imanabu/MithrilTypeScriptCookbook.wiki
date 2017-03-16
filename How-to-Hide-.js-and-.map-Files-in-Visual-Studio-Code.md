## Problem

In the Visual Studio Code Explorer, you want to hide .js and .map files from the list so that you would only see .ts file if that's present in the same directory otherwise show .js file.

## Solution

Go to the Visual Studio code **File -> Preferences -> Settings, and if "files.exclude" setting is already there add the last two lines of the example below with .js and .map. If it is not present, add the whole block into your configuration. If the example below looks out of context, see my full example in the next section.

    "files.exclude": {
        "/.git": true,
        "/.svn": true,
        "/.hg": true,
        "/.DS_Store": true,
        "/*.js": {"when": "$(basename).ts"},
        "/*.map": {"when": "$(basename).map"}
    }

### Here is my whole configuration I use.

Another minior tip. I use powershell as my integrated terminal and I don't want to reopen my previous project when I start it.

    // Place your settings in this file to overwrite the default settings
    {
        "terminal.integrated.shell.windows": "C:\\WINDOWS\\Sysnative\\WindowsPowerShell\\v1.0\\powershell.exe",
        "window.reopenFolders": "none",
        "files.exclude": {
            "**/.git": true,
            "**/.svn": true,
            "**/.hg": true,
            "**/.DS_Store": true,
            // "**/*.js": {"when": "$(basename).ts"},
            "**/*.map": {"when": "$(basename).map"}
        }
    }




