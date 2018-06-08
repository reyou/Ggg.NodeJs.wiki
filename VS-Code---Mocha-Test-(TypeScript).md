Below VS Code configuration will enable you to run current Mocha Test File with debugger attached.

```
{
      "type": "node",
      "request": "launch",
      "name": "Mocha Test (TypeScript)",
      "cwd": "${workspaceRoot}",
      "program": "${workspaceFolder}/node_modules/mocha/bin/_mocha",
      "args": [
        "-u",
        "tdd",
        "-r",
        "ts-node/register",
        "--timeout",
        "999999",
        "--colors",
        "${file}"
      ],
      "internalConsoleOptions": "openOnSessionStart"
    }
```